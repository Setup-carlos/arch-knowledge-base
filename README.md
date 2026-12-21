# arch-knowledge-base

面向系统架构设计师（以《系统架构设计师教程（第 2 版）》为知识锚点）与现代一线工程实践（Staff / Principal Architect 视角）的长期架构知识库。

所有核心笔记遵循统一的 **YAML frontmatter** 与 **六问分析法（Six-Question Framework）**：
1. **是什么（边界）**
2. **为什么需要（痛点）**
3. **底层原理（机制）**
4. **怎么协同（交互）**
5. **故障影响（边界 / 退化）**
6. **替代方案 / 演进对照（权衡）**

---

## 🧭 总索引导航

### 宪章与元数据（Meta & Charter）
| 模块 | 文档 | 核心内容 |
| :--- | :--- | :--- |
| **工程流水线** | [`docs/engineering-pipeline.md`](docs/engineering-pipeline.md) | 6 阶段开发闭环（Frame → Design → Decide → Build & Guard → Operate → Evolve）、心智模型与工程护栏 |
| **术语表** | [`00-meta/glossary.md`](00-meta/glossary.md) | 架构、质量属性、分布式与安全高频术语对齐 |
| **技术演进对照** | [`00-meta/tech-evolution.md`](00-meta/tech-evolution.md) | 教材经典方案 vs 现代一线工程实践演进表 |

### 01. 基础底座（Foundations）
| 章节 | 文档 | 核心主题 |
| :--- | :--- | :--- |
| **Ch01 绪论** | [`01-foundations/ch01-intro/01-4plus1-views.md`](01-foundations/ch01-intro/01-4plus1-views.md) | 4+1 架构视图与利益相关者视角映射 |
| **Ch01 绪论** | [`01-foundations/ch01-intro/02-architect-capability-model.md`](01-foundations/ch01-intro/02-architect-capability-model.md) | 架构演进与架构师能力模型（工具使用者 → 系统设计者 → 架构治理者） |
| **Ch06 数据库** | [`01-foundations/ch06-database/01-database-orm-and-nosql.md`](01-foundations/ch06-database/01-database-orm-and-nosql.md) | 范式/反范式权衡、B+Tree 索引、ORM 陷阱与 NoSQL 混合持久化选型 |

### 02. 架构核心（Architecture Core）
| 章节 | 文档 | 核心主题 |
| :--- | :--- | :--- |
| **Ch07 架构风格** | [`02-architecture-core/ch07-arch-styles/01-arch-styles-and-dssa.md`](02-architecture-core/ch07-arch-styles/01-arch-styles-and-dssa.md) | 五大经典架构风格、混合组合与特定领域软件架构（DSSA） |
| **Ch08 质量评估** | [`02-architecture-core/ch08-quality-eval/01-quality-attributes-and-atam.md`](02-architecture-core/ch08-quality-eval/01-quality-attributes-and-atam.md) | 质量属性场景六要素、ATAM 效用树、敏感点与权衡点 |
| **Ch09 可靠性** | [`02-architecture-core/ch09-reliability/01-reliability-fault-tolerance-idempotency.md`](02-architecture-core/ch09-reliability/01-reliability-fault-tolerance-idempotency.md) | MTBF/MTTR 串并联模型、故障防护四件套与幂等实现三板斧 |
| **Ch10 架构演化** | [`02-architecture-core/ch10-evolution/01-architecture-evolution.md`](02-architecture-core/ch10-evolution/01-architecture-evolution.md) | 互联网流量演化阶梯、绞杀者模式（Strangler Fig）与遗留系统改造 |

### 03. 领域实践与现代工程专题（Domain Practices）
| 章节 / 专题 | 文档 | 核心主题 |
| :--- | :--- | :--- |
| **Ch14 云原生** | [`03-domain-practices/ch14-cloud-native/01-cloud-native-architecture.md`](03-domain-practices/ch14-cloud-native/01-cloud-native-architecture.md) | 不可变基础设施、声明式控制循环、12-Factor 与编排层级权衡 |
| **Ch15 微服务** | [`03-domain-practices/ch15-soa-microservice/01-soa-rest-microservices.md`](03-domain-practices/ch15-soa-microservice/01-soa-rest-microservices.md) | SOA / REST / 微服务演进、模块化单体与分布式单体反模式 |
| **Ch18 安全架构** | [`03-domain-practices/ch18-security-arch/01-security-models-and-zero-trust.md`](03-domain-practices/ch18-security-arch/01-security-models-and-zero-trust.md) | BLP、Biba、Clark-Wilson、WPDRRC 与现代零信任 / DevSecOps |
| **Ch19 大数据** | [`03-domain-practices/ch19-big-data/01-lambda-kappa-lakehouse.md`](03-domain-practices/ch19-big-data/01-lambda-kappa-lakehouse.md) | Lambda、Kappa 与现代湖仓一体（Iceberg / Delta / Paimon） |
| **现代专题：SRE** | [`03-domain-practices/observability-and-slo.md`](03-domain-practices/observability-and-slo.md) | 可观测性三支柱（Metrics/Logs/Traces）、OpenTelemetry、SLO 与错误预算治理 |
| **现代专题：一致性** | [`03-domain-practices/distributed-consistency-and-transactions.md`](03-domain-practices/distributed-consistency-and-transactions.md) | 双写问题、Transactional Outbox、CDC（Debezium）、Saga 编排/协同与对账兜底 |

### 04. 实战决策、源码解剖与设计推演（Labs, ADR & Kata）
| 类型 | 文档 | 核心主题 |
| :--- | :--- | :--- |
| **ADR-001** | [`04-labs-and-adr/adr/20261221-airflow3-component-decoupling.md`](04-labs-and-adr/adr/20261221-airflow3-component-decoupling.md) | 分布式任务调度平台控制面拆分（API Server 与 DAG Processor 解耦） |
| **ADR-002** | [`04-labs-and-adr/adr/20261221-oss-fork-sync-and-multiarch-docker.md`](04-labs-and-adr/adr/20261221-oss-fork-sync-and-multiarch-docker.md) | 开源项目二开的 `upstream` 分支同步与多架构（x86 → ARM64）Docker 构建策略 |
| **源码解剖 #1** | [`04-labs-and-adr/source-dissection/01-cloudbeaver-architecture.md`](04-labs-and-adr/source-dissection/01-cloudbeaver-architecture.md) | CloudBeaver 分层架构、GraphQL 契约与双栈构建机制（OSGi/Tycho + pnpm Monorepo） |
| **源码解剖 #2** | [`04-labs-and-adr/source-dissection/02-cloudbeaver-graphql-and-plugins.md`](04-labs-and-adr/source-dissection/02-cloudbeaver-graphql-and-plugins.md) | CloudBeaver GraphQL Schema 扩展点、Resolver 鉴权与前后端插件机制 |
| **设计推演 #1** | [`04-labs-and-adr/kata/01-multi-tenant-sql-sandbox-gateway.md`](04-labs-and-adr/kata/01-multi-tenant-sql-sandbox-gateway.md) | 多租户 SQL 执行沙箱网关（完整 6 阶段推演：边界、容量估算、权衡表与 Pre-mortem） |
| **设计推演 #2** | [`04-labs-and-adr/kata/02-high-concurrency-distributed-scheduler.md`](04-labs-and-adr/kata/02-high-concurrency-distributed-scheduler.md) | 高并发分布式任务调度器（时间轮、多活分片、租约 Fencing Token 与惊群治理） |

---

## 🛠️ 仓库规范与自动化校验

- **CI 自动校验**：通过 `.github/workflows/validate-kb.yml` 自动检查所有笔记的 YAML frontmatter 与目录结构规范。
- **公私隔离原则**：本仓库为公开仓，仅收录脱敏后的通用架构方法、模型与决策模板；内部环境拓扑、凭证参数与个人工具笔记统一留存于私有仓。
