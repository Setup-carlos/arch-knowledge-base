# Engineering Pipeline & Architecture Operating System

> 本文档定义了一套可重复执行的个人架构设计与工程开发流水线，作为日常研发、开源二开及 AI 协作（Codex / Gemini）的统一基准。

## 1. 核心元认知（5 Principles）

1. **Trade-off Over Best Practice**：任何方案必须明确“换取了什么、牺牲了什么、适用边界在哪里”。
2. **One-Way Door vs. Two-Way Door**：可逆决策快速试错；不可逆决策（Schema、核心协议、安全边界、多租户隔离）必须先写文档评审与最小验证。
3. **Design for Failure**：默认组件会挂、会慢、会重试、会乱序；先评估爆炸半径，再设计幂等、降级与恢复路径。
4. **Evidence-Driven**：用基准数据、SLO 指标、成本估算与可复现实验代替主观经验。
5. **Writing is Thinking**：以异步书面协作为标准，确保陌生工程师能在 5 分钟内看懂背景、方案与风险。

---

## 2. 六阶段开发闭环（6-Stage Pipeline）

| 阶段 | 核心动作 | 标准产物 | 对应检查点 |
| :--- | :--- | :--- | :--- |
| **1. Frame** | 明确目标、Non-goals、约束与量化指标（延迟/吞吐/可用性） | 1 页 RFC / Problem Statement | 是否回答了“为什么需要”与“不做什么”？ |
| **2. Design** | 划分系统边界与数据/控制流，给出 2~3 个备选方案并对比权衡 | C4 图（Context/Container）+ 权衡表 | 是否识别了单点瓶颈与核心依赖？ |
| **3. Decide** | 敲定方案，记录关键假设、风险及回滚条件 | ADR（`YYYYMMDD-topic.md`） | 不可逆变更是否已留痕？ |
| **4. Build & Guard** | 小步提交、声明式可复现环境、自动化校验与安全门禁 | 脚本/容器配置 + CI Gate | 能否在干净环境中一键复现？ |
| **5. Operate** | 定义健康检查、告警阈值与回滚 Runbook，上线前做事前故障推演 | Runbook + 可观测性清单 | 是否明确了故障降级与恢复步骤？ |
| **6. Evolve** | 事后做无指责复盘（Blameless Post-mortem），提炼避坑规则 | Scars / 规则更新 | 经验是否已沉淀回知识库并更新 `AGENTS.md`？ |

---

## 3. 硬性工程规则（Guardrails）

- **No Doc, No Major Code**：预计超过半天的改造，先完成简版 RFC 或 ADR，再动手编码。
- **Small & Atomic Commits**：每次提交只做一件事，遵循 Conventional Commits（`feat:` / `fix:` / `docs:` / `refactor:` / `chore:`），说明 **Why** 而不仅是 What。
- **Reproducible by Default**：环境与服务编排统一沉淀为脚本或声明式配置，杜绝“仅本机可运行”。
- **English-First Metadata**：目录名、文件名、Commit message 与核心标签优先使用规范英文，正文按需中英对照。
- **Public vs. Private Isolation**：公开仓库仅存放脱敏后的通用方法、模型与实验模板；敏感拓扑、内部参数与个人踩坑记忆保留在私有仓库。

---

## 4. AI 协作约定

在调用 AI 辅助设计、编码或排障时，按以下顺序交互：

1. **先对齐阶段**：明确当前处于 `Frame / Design / Decide / Build / Operate / Evolve` 哪一步。
2. **强制六问审校**：评估新组件时，依次检查“是什么、为什么需要、底层原理、怎么协同、故障影响、替代方案”。
3. **审查后再合入**：AI 生成的规则、文档与代码统一通过 Git Diff / PR 审查与 CI 校验后合入 `main`。
