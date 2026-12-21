---
title: "ADR-001: 分布式任务调度平台控制面拆分（API Server 与 DAG Processor 解耦）"
chapter: "04-labs-and-adr"
status: accepted
tags: [adr, airflow, distributed-systems, control-plane, decoupling, systemd]
updated: 2026-12-21
---

# ADR-001: 分布式任务调度平台控制面拆分（API Server 与 DAG Processor 解耦）

- **状态**：Accepted（已采纳）
- **日期**：2026-12-21
- **决策门类**：单向门偏重（涉及核心进程拓扑、API 契约、部署编排与运维 Runbook）
- **关联方法**：[工程流水线](../../docs/engineering-pipeline.md) / [ATAM 质量属性评估](../../02-architecture-core/ch08-quality-eval/01-quality-attributes-and-atam.md)

---

## 1. 背景与问题陈述（Context）

在早期的分布式任务调度架构（如 Apache Airflow 2.x）中，Web UI、REST API 与部分控制面职责耦合在单一的 `webserver` 进程中，且 DAG 文件解析常常与调度循环（`scheduler`）争抢资源并直接暴露元数据数据库访问。随着任务规模与并发数上升，带来三类核心痛点：

1. **爆炸半径大**：用户编写的异常 DAG 代码在解析阶段阻塞或崩溃，会直接拖慢核心调度甚至影响接口响应。
2. **安全边界模糊**：执行侧（Worker）与解析侧（Parser）若直连元数据库，一旦发生依赖注入或配置误操作，凭证与数据权限暴露面过大。
3. **独立扩缩容困难**：API 访问流量、DAG 解析负载与任务调度负载的瓶颈模型完全不同，耦合部署导致资源浪费与扩容迟钝。

---

## 2. 备选方案与权衡（Options Considered）

| 方案 | 描述 | 优势 | 代价 / 风险 |
| :--- | :--- | :--- | :--- |
| **方案 A：维持单体控制面** | 保留 `webserver` + 内嵌解析逻辑，仅靠垂直升配缓解 | 改动成本最低、运维单元少 | 未解决故障隔离与数据库直连风险，演进天花板低 |
| **方案 B：控制面解耦（采纳）** | 拆分为独立 `api-server` 与 `dag-processor`，搭配 `scheduler`、`triggerer`、`worker` 通过执行 API 协作 | 故障隔离清晰、执行侧收口 API 边界、各组件可独立扩缩容与重启 | **服务单元增多、配置项变复杂**（需对齐 `execution_api_server_url`、迁移顺序与服务守护） |
| **方案 C：全面容器化重构并引入外部 Serverless 解析** | 一次性迁移至 K8s + 外部动态构建流水线 | 弹性最强、标准化程度高 | 基础设施改造成本过高，超出当前阶段团队运维投入 ROI |

---

## 3. 决策与核心理由（Decision）

**采纳方案 B**：在升级至 Airflow 3.x 架构时，按职责将控制面拆分为独立的 **`api-server`** 与 **`dag-processor`**，与 `scheduler`、`triggerer` 及计算侧 `worker` 协同运行，并采用声明式用户级服务编排（如 `systemctl --user` 配合统一环境文件 `airflow.env` 与 `linger`）实现轻量级可复现运维。

核心权衡点（Trade-off Point）：
- **换取了**：更好的**可靠性/故障隔离**（DAG 解析异常不拖垮 API 与调度主循环）、**安全性**（Worker 通过 Execution API 收口访问）以及**可修改性/弹性**（各角色独立启停与扩缩容）。
- **牺牲了**：初期部署复杂度与排障认知负担（需要维护更多服务单元、环境变量与 `airflow db migrate` 启动先后顺序）。

---

## 4. 后果与风险缓解（Consequences & Mitigations）

1. **进程与配置复杂度上升**
   - *缓解措施*：集中管理 `airflow.env`，将数据库迁移、组件健康检查与启停顺序固化为统一编排脚本，杜绝手工零散启停。
2. **执行侧与控制面 API 通信依赖**
   - *缓解措施*：上线前重点校验 `execution_api_server_url` 可达性与鉴权配置；明确控制面重启时的 Worker 退避重试策略，确保任务状态上报幂等。
3. **运维环境会话依赖（无头节点）**
   - *缓解措施*：使用 `systemctl --user` 时预先启用用户级 `linger`，并检查 D-Bus 会话状态，避免 SSH 断开后服务被回收。

---

## 5. 重评触发条件（Review Triggers）

当出现以下任一信号时，重新评估是否从“用户级 `systemd` 多节点编排”迁移至方案 C（K8s / 容器编排）：
- 需要秒级弹性扩缩容 Worker 应对突发任务波峰；
- 集群规模超过当前人工脚本与静态节点维护的效率拐点；
- 需要多团队强隔离的租户级资源配额与依赖环境隔离。
