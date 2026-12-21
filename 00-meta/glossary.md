# Glossary（核心术语与缩写对照表）

> 收录《系统架构设计师教程（第2版）》及现代工程实践中高频出现的架构术语、英文全称与一句话边界定义。

## 1. 架构设计与建模

| 缩写 / 术语 | 英文全称 | 核心定义与边界 |
| :--- | :--- | :--- |
| **4+1 View Model** | Kruchten 4+1 Architectural View Model | 通过逻辑、开发、进程、物理四视图加场景视图实现关注点分离。 |
| **C4 Model** | Context / Container / Component / Code | 轻量级分层架构绘图模型，比 UML 更适合敏捷团队与代码对齐。 |
| **ADR** | Architecture Decision Record | 记录一次关键架构决策的背景、备选方案、权衡与后果的短文档。 |
| **RFC** | Request for Comments | 重大变更前用于异步讨论与评审的设计提案（Design Doc）。 |
| **DSSA** | Domain-Specific Software Architecture | 面向特定垂直领域的参考架构与可复用构件库。 |
| **ADM** | Architecture Development Method | TOGAF 中用于推进企业架构演进的迭代方法论。 |

## 2. 质量属性与评估

| 缩写 / 术语 | 英文全称 | 核心定义与边界 |
| :--- | :--- | :--- |
| **ATAM** | Architecture Tradeoff Analysis Method | 基于质量属性效用树与场景，识别敏感点与权衡点的架构评估方法。 |
| **SAAM** | Software Architecture Analysis Method | 早期的架构分析方法，主要关注可修改性等质量属性。 |
| **CBAM** | Cost Benefit Analysis Method | 在 ATAM 基础上引入成本与收益估算，辅助排定演进优先级。 |
| **SLO / SLI / SLA** | Service Level Objective / Indicator / Agreement | 服务质量指标、目标与对外契约，用于量化可靠性而非口头承诺。 |
| **RTO / RPO** | Recovery Time / Point Objective | 灾难恢复的“最大允许停机时长”与“最大允许数据丢失窗口”。 |
| **MTBF / MTTR** | Mean Time Between Failures / To Repair | 平均无故障时间与平均修复时间，共同决定系统可用性。 |

## 3. 分布式、数据与云原生

| 缩写 / 术语 | 英文全称 | 核心定义与边界 |
| :--- | :--- | :--- |
| **SOA** | Service-Oriented Architecture | 通过标准化服务契约与总线（ESB）整合异构企业系统的架构风格。 |
| **Lambda / Kappa** | Lambda / Kappa Architecture | 批流双链路（Lambda）vs 纯流式重放（Kappa）大数据处理架构。 |
| **Idempotency** | Idempotency（幂等性） | 同一操作执行一次与执行多次产生完全相同的系统状态，是容错重试的前提。 |
| **Backpressure** | Backpressure（背压） | 下游处理不及上游生产时，向上游反馈降速以防系统内存崩溃（OOM）。 |
| **Circuit Breaker** | Circuit Breaker（熔断器） | 下游故障率超阈值时快速失败，阻断雪崩并保留恢复探测窗口。 |
| **WPDRRC** | Warning, Protection, Detection, Response, Recovery, Counterattack | 信息安全保障体系六环节闭环模型。 |
| **BLP / Biba / Clark-Wilson** | Bell-LaPadula / Biba / Clark-Wilson | 分别侧重**机密性**（不上读不下写）、**完整性**（不下读不上写）与**商业交易完整性**的经典安全模型。 |
