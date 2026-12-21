# Tech Evolution（教材知识点 vs 现代工程实践）

> 教材提供稳定的底层抽象与概念骨架，但部分工具链与实现形态已发生显著演进。本表用于对齐“经典理论”与“现代一线实践”，避免照搬过时方案。

| 领域 / 章节 | 教材常见表述 | 现代工程演进方向 | 权衡与迁移提示 |
| :--- | :--- | :--- | :--- |
| **架构视图与建模**（Ch01 / Ch02） | 重量级 UML 全套图、Rational Rose 风格 | **C4 Model** + Docs-as-Code（Mermaid / PlantUML / SVG）+ OpenAPI / Protobuf 契约 | 优先画与代码、部署拓扑能保持同步的图，避免维护无人更新的静态大图。 |
| **软件过程**（Ch05） | 瀑布、RUP（统一过程）、详尽前期规格书 | 敏捷迭代 + Trunk-Based Development + **CI/CD 门禁** + Feature Flags | 仍需对“单向门决策”做轻量 RFC/ADR 评审，不能以敏捷为由跳过设计。 |
| **数据存储**（Ch06） | 传统单体关系库 + 基础分库分表 | **云原生数据库 / 分布式 SQL**（TiDB/CockroachDB）+ **湖仓一体**（Iceberg/Delta/Paimon） | 中小规模优先垂直扩展与读写分离；跨机房多写与分布式事务带来极高运维复杂度。 |
| **分布式与服务化**（Ch15） | SOA + 重量级 ESB 企业服务总线 | **微服务 / 模块化单体** + gRPC / REST + Service Mesh / API Gateway | 警惕过早拆分微服务；团队规模与部署边界没到之前，模块化单体通常更划算。 |
| **大数据处理**（Ch19） | Hadoop MR + 传统 Lambda 批流分离 | **Spark / Flink** + **Kappa / 流批一体** + 列存湖表 + 声明式编排（如 Airflow 3.x） | Lambda 的核心痛点是双份业务逻辑维护成本高；优先用统一引擎或湖表统一读写语义。 |
| **运维与可靠性**（Ch09 / Ch10） | 人工变更手册、事后救火、单机冗余 | **IaC**（Terraform/Ansible）+ **容器编排**（Docker/K8s）+ **可观测性三支柱**（Metrics/Logs/Traces） | 追求“可复现与可回滚”，上线前执行 Pre-mortem，上线后做 Blameless Post-mortem。 |
| **安全治理**（Ch04 / Ch18） | 边界防火墙、静态口令、物理隔离为主 | **零信任**（Zero Trust）、mTLS、OIDC/OAuth2、SBOM 供应链安全与 Secret 扫描 | 默认内网也不可信，将权限收紧为最小权限（Least Privilege）并自动化密钥轮换。 |
