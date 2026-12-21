---
title: "System Design Kata #2：高并发分布式任务调度器"
chapter: "04-labs-and-adr"
status: reviewed
tags: [system-design, kata, scheduler, distributed-systems, celery, time-wheel, idempotency, lease, backpressure]
updated: 2026-12-21
---

# System Design Kata #2：高并发分布式任务调度器

> 本篇推演严格遵循 [`docs/engineering-pipeline.md`](../../docs/engineering-pipeline.md) 的 **6 阶段闭环（Frame → Design → Decide → Build & Guard → Operate → Evolve）**，展示如何设计一个可横向扩展、无单点故障、能扛住整点“惊群效应”的分布式任务调度平台。

---

## Stage 1. Frame（定义问题、边界与量化指标）

### 1.1 场景背景
平台需要统一编排并执行两类任务：**定时批处理 / DAG 依赖工作流**（如每小时/每日数仓任务）与 **海量秒级/延迟触发任务**（如超时取消、重试补偿、数据异步校验），要求任务“**不丢、不乱、尽量只执行一次（或业务幂等下至少一次）**”。

### 1.2 核心边界（In / Out of Scope）
- **In Scope**：任务定义与版本管理、Cron / 延迟 / DAG 依赖调度、分布式 Worker 任务派发与心跳保活、失败重试与超时熔断、手动补数（Backfill）与重跑、调度状态可观测性。
- **Out of Scope**：不负责替代流计算引擎（如 Flink）做毫秒级有状态窗口聚合；不保证跨异构下游业务的分布式强事务（依赖业务侧幂等键实现最终一致）。

### 1.3 量化非功能指标（SLO / 约束）
| 维度 | 目标值（假设基线） | 说明 |
| :--- | :--- | :--- |
| **任务规模** | **100,000+** 注册任务，日均触发 **500 万次** | 含高频延迟任务与低频复杂 DAG |
| **整点峰值** | **00:00 / 整点** 瞬时 **2,000 任务/秒** 入队 | 典型批处理“惊群（Thundering Herd）”场景 |
| **调度延迟（Scheduling Lag）** | **P99 < 3s**（触发时间到 Worker 开始执行） | 对齐 [`observability-and-slo.md`](../../03-domain-practices/observability-and-slo.md) |
| **可用性 SLO** | 调度控制面 **99.95%**，Worker 集群支持无损扩缩容 | 单节点宕机后 **30s 内** 完成租约接管 |
| **执行语义** | **At-Least-Once（至少一次）+ 任务级幂等** | 避免误以为分布式调度能天然做到严格 Exactly-Once |

---

## Stage 2. Design（拓扑结构、数据流与核心组件）

### 2.1 控制面与执行面解耦拓扑
参考现代调度架构（如 Airflow 3.x / Temporal 思路，详见 [`ADR-001`](../adr/20261221-airflow3-component-decoupling.md)），严格拆分 **控制面、解析面、调度面、执行面**：

```text
用户 / CI/CD / 上游系统
    └──> [1] API Server (无状态：CRUD / 手动触发 / 状态查询 / 鉴权)
    └──> [2] DAG / 定义解析器 (独立进程：解析定义、语法校验、版本快照，不阻塞调度)
                    │
                    ▼ (写入元数据与版本化状态)
            [3] 元数据存储 (PostgreSQL：分片任务表 / 运行实例表 / 租约表)
                    │
                    ▼ (分片扫描 + 预加载时间轮 / 异步推入队列)
            [4] Scheduler 集群 (多活分片：Slot 抢占 + 租约续期 + 触发计算)
                    │
                    ▼ (削峰与解耦)
            [5] 任务队列 (Redis / RabbitMQ / Kafka，按优先级与租户分 Queue)
                    │
                    ▼ (拉取执行 + 定期心跳 + 上报状态)
            [6] Worker 执行集群 (按 CPU / IO / GPU 标签隔离 Pool，支持优雅退出)
```

### 2.2 瓶颈与容量估算（Back-of-the-Envelope）
- **数据库行锁瓶颈（最常见死法）**：如果 10 个 Scheduler 每秒都执行 `SELECT * FROM task WHERE next_run_time <= NOW() FOR UPDATE`，整点 2,000 TPS 会瞬间打满 DB 连接池并引发严重锁争用。
  - **解法**：**两级调度 + 分片（Sharding）**——将任务哈希映射到固定 Slot（如 256 个 Slot），各 Scheduler 只认领部分 Slot；提前 **60 秒** 批量拉取即将到期任务进入本地内存**分层时间轮（Hierarchical Timing Wheel）**，到期瞬间批量推进 MQ 队列。
- **Worker 吞吐估算**：假设平均单个轻量任务执行耗时 `2s`，单台 4C8G Worker 并发度 `20`，单机吞吐约 `10 task/s`；扛住持续 `200 task/s` 需要 `20` 台 Worker，整点 `2,000 task/s` 峰值靠 **MQ 削峰缓冲** + **优先级队列** 消化，而非盲目按峰值买 10 倍机器。

---

## Stage 3. Decide（关键架构权衡与 ADR 摘要）

| 决策点 | 备选方案 A | 备选方案 B | 最终决策与理由 |
| :--- | :--- | :--- | :--- |
| **执行保证语义** | 尝试实现分布式 Exactly-Once | **At-Least-Once + 业务幂等键** | **选 B**：网络分区与进程崩溃无法 100% 消除“执行完但 ACK 丢了”的窗口；调度器通过分配全局唯一 `(task_id, schedule_time, attempt)` 幂等键，由下游任务保证重入安全。 |
| **任务派发模式** | Scheduler 直接 HTTP 推送给 Worker（Push） | **MQ 队列解耦 + Worker 主动拉取（Pull）** | **选 B**：Pull 模式天然具备 **背压（Backpressure）** 能力——Worker 满载时不再拉取，避免被整点流量直接打挂，也方便不同算力规格的 Worker 按能力消费。 |
| **Scheduler 高可用** | 单主备（Active-Passive，依靠 ZK/etcd 选主） | **多活分片（Active-Active Sharding + DB/Redis 租约）** | **选 B**：单主模式容易在十万级任务下触及单机 CPU/内存天花板；多活分片可随任务量线性扩容，且单个 Scheduler 挂掉只影响它负责的 `1/N` Slot。 |
| **DAG 解析与执行隔离** | Scheduler 进程内直接解析用户脚本 | **独立 DAG Processor 解析并生成快照** | **选 B**：隔离不可信/慢解析代码，防止一个死循环或高内存 DAG 定义直接拖垮整个调度核心。 |

---

## Stage 4. Build & Guard（事前故障推演 Pre-mortem & 护栏）

提前列出上线后最致命的 **4 个故障剧本（Failure Modes）** 与防线：

1. **故障剧本 1：整点惊群与重试风暴（Retry Storm）**
   - **护栏**：Cron 调度支持 **Jitter（随机抖动偏移，如 0~15s）** 分散整点压力；任务失败重试强制采用 **指数退避 + 抖动（Exponential Backoff + Jitter）** 并设置最大重试次数上限，防止上游宕机恢复瞬间被重试流量二次打垮。
2. **故障剧本 2：脑裂或网络抖动导致任务被重复派发（Zombie / Split-Brain）**
   - **护栏**：采用 **租约（Lease）+ 递增 Fencing Token（版本号）**。Worker 每 `10s` 上报心跳续约，超时 `30s` 判定失联并触发重新调度；原 Worker 若恢复后迟到上报状态，存储层校验 `attempt/token` 过期则直接丢弃，防止旧状态覆盖新状态。
3. **故障剧本 3：调度器长时间停机恢复后的“历史任务雪崩”（Misfire Flood）**
   - **护栏**：每个任务显式配置 **Misfire 策略**：
     - `SKIP / IGNORE_MISSED`：丢弃错过窗口（适合监控探测类任务）；
     - `FIRE_ONCE`：仅补执行最新一次（适合状态刷新/同步快照）；
     - `CATCHUP_ALL`：限速分批补齐（仅适合必须逐天核算的账务/数仓任务）。
4. **故障剧本 4：长耗时僵尸任务霸占 Worker 槽位**
   - **护栏**：区分 **硬超时（Hard Timeout）** 与 **心跳超时**；Worker 执行子进程采用独立进程组或容器隔离，超时后先发 `SIGTERM` 优雅退出，宽限期后发 `SIGKILL` 强制回收，并清理临时文件。

---

## Stage 5. Operate（可观测性与 Day-2 运维）

- **结构化日志字段**：每条调度与执行日志统一包含 `trace_id`、`dag_id`、`task_id`、`run_id`、`attempt`、`queue_name`、`worker_id`、`scheduling_lag_ms`、`exec_duration_ms`、`status`、`error_code`。
- **核心 SLI / 告警**：
  - `Scheduling Lag` P99 > `10s` 持续 5 分钟 → **P1 告警**（区分是 Scheduler 扫描慢还是 Worker 容量不足/队列积压）；
  - **孤儿/僵尸任务数（Orphan Tasks）** > `0` 且超过 10 分钟未自动恢复 → **P2 告警**；
  - 某个核心 Queue 积压深度持续上涨 > `1,000` → 触发 Worker 自动扩缩容（HPA / KEDA）或扩容提醒。
- **Runbook 动作**：提供**按队列/租户一键暂停派发（Pause Queue）**、**安全剔除异常 Worker（Drain Mode）** 以及 **按时间范围限速补数（Throttled Backfill）** 工具。

---

## Stage 6. Evolve（演进路径与复审触发器）

- **V1（MVP）**：单实例 Scheduler + 独立 DAG Processor + PostgreSQL 元数据 + Redis/Celery Worker 池 + 基础结构化日志。
- **V2（高可用与隔离）**：多活分片 Scheduler（Slot + 租约）+ 分优先级/分租户 Queue（隔离慢任务）+ 租约 Fencing Token + OTel 全链路追踪。
- **V3（弹性与智能化）**：基于队列深度的 Worker 弹性伸缩（KEDA）+ 历史耗时预测与 SLA 违约提前预警 + 自动归档冷历史运行记录（分区表 TTL）。
- **复审触发器（Review Triggers）**：
  - 当单库 PostgreSQL 任务元数据表超过 **1 亿行** 或写入 TPS 超过 **5,000** 时，启动冷热数据归档并评估任务状态表分库分表；
  - 当业务出现大量 **毫秒级/超长生命周期（数月等待人工审批）状态机工作流** 时，引入专用 Workflow-as-Code 引擎（如 Temporal）承载长流程，而不是硬改 Cron 调度器。
