---
title: "ADR-002：开源项目二开的 upstream 分支同步与多架构 Docker 构建策略"
chapter: "04-labs-and-adr"
status: accepted
tags: [adr, oss, gitops, upstream-sync, docker, buildx, multi-arch, arm64, cloudbeaver]
updated: 2026-12-21
---

# ADR-002：开源项目二开的 upstream 分支同步与多架构 Docker 构建策略

- **状态**：Accepted（已采纳）
- **日期**：2026-12-21
- **决策范围**：适用于所有需要长期维护二次开发的开源项目（典型示例：基于 `dbeaver/cloudbeaver` 的双栈构建与容器化交付）。
- **关联文档**：[CloudBeaver 分层架构与双栈构建](../source-dissection/01-cloudbeaver-architecture.md) / [CloudBeaver GraphQL 与插件机制](../source-dissection/02-cloudbeaver-graphql-and-plugins.md) / [工程流水线](../../docs/engineering-pipeline.md)

---

## 1. 背景与痛点（Context）

在对大型开源项目（如 CloudBeaver）进行二次开发并部署到目标运行环境时，通常面临两类长期工程风险：

1. **上游同步失控（Fork Drift）**
   如果直接修改 `main` / 核心文件而不隔离定制变更，经过 2~3 个上游大版本迭代后，Git 合并冲突会指数级放大，最终被迫“锁死在旧版本”，错失安全补丁与新数据库驱动支持。
2. **跨架构构建与交付不一致（x86_64 → ARM64）**
   开发机通常为 `linux/amd64` 或 Windows x86_64，而生产/目标服务器可能包含 `linux/arm64` 节点。若在开发机直接 `docker build` 产出的镜像推往 ARM64 服务器，会直接因架构不匹配（`exec format error`）或 JNI 原生依赖缺失而启动失败；若完全依赖目标服务器现场编译双栈代码（Maven/Tycho + pnpm），则耗时极长且受内网镜像源限制。

---

## 2. 决策内容（Decision）

采用 **“上游只读镜像 + 独立扩展分支 + 不可变多架构构建”** 策略：

### 2.1 分支与上游同步策略
- **`upstream` 远程仅作只读基线**：保持本地 `main`（或对应版本基线分支）严格追踪上游官方仓库，**禁止**在 `main` 上直接提交业务定制代码。
- **定制改动隔离在独立分支 / 扩展插件内**：
  - 使用独立功能分支（如 `dev_*` / `feat/*`）承载二开改动；
  - 新功能优先通过项目原生扩展点（如独立 OSGi Bundle、前端 `plugin-*` 包）挂载，尽量做到“零改动或微改动核心文件”。
- **定期小步 `rebase` / 版本升级**：以**上游 Release Tag** 为锚点定期拉取同步（而非盲目追上游 `HEAD`），升级前在隔离环境跑通完整构建与核心冒烟测试。

### 2.2 构建与多架构 Docker 交付策略
- **锁定工具链与版本标签**：明确固定构建期 JDK、Maven 本地仓配置、Node/pnpm 版本及基础镜像 Tag，严禁使用 `:latest` 等可变标签。
- **分层构建（Build Once, Package Multi-Arch）**：
  - 平台无关产物（如前端静态资源 `webapp/`、纯 Java Bytecode Jar）在高速构建机一次性编译产出；
  - 最终运行镜像通过 `docker buildx` 生成支持目标平台（`linux/amd64,linux/arm64`）的镜像清单（Manifest List），或显式指定 `--platform` 针对目标架构打包，确保基础镜像、JDK 运行时与原生库（如有）严格匹配目标架构。
- **镜像标签可追溯**：统一使用 `<version>-<git-short-sha>`（如 `25.x-a1b2c3d`）命名，确保任何线上实例都能回溯到确切的代码提交。

---

## 3. 备选方案对比（Alternatives Considered）

| 方案 | 核心优势 | 代价 / 局限 | 结论 |
| :--- | :--- | :--- | :--- |
| **A. 硬 Fork 后直接改核心源码** | 短期上线最快，无扩展点心智负担 | 上游升级冲突极重，极易演变成无人敢动的“死分支” | **拒绝**（长期维护成本过高） |
| **B. 在目标 ARM64 服务器现场源码编译** | 无需处理跨架构镜像构建与传输 | 编译慢、消耗生产/目标机 CPU 与内存、易受网络波动影响 | **拒绝**（违背不可变基础设施原则） |
| **C. 只读基线 + 插件隔离 + Buildx 多架构镜像** | **升级冲突最小、交付可复现、跨架构安全** | 前期需花时间理清扩展点与构建脚本配置 | **采纳** |

---

## 4. 影响与后果（Consequences）

### 正向收益
- **降低升级阻力**：跟进上游安全补丁时，只需更新基线 Tag 并重放隔离分支/插件，冲突面被极大压缩。
- **消除“环境漂移”**：统一通过带 Commit SHA 的容器镜像交付，杜绝目标机现场拼装依赖。
- **天然适配异构集群**：同一套 Dockerfile 与构建流水线可同时覆盖 x86_64 开发测试与 ARM64 目标部署。

### 代价与约束
- 团队需要遵守分支纪律（不在基线分支提交业务改动），并在二开初期多花一点时间封装扩展点。
- 若上游破坏性调整了底层扩展点接口（Breaking Change），仍需配合契约/编译门禁人工适配一次。

---

## 5. 最小验证门禁与复审触发器（Review Triggers）

### 交付前最小门禁
1. **构建门禁**：`mvn` / `pnpm` 双栈编译零错误，且产物镜像标签包含 Git SHA。
2. **架构校验**：通过 `docker buildx imagetools inspect <image>` 确认 Manifest 包含预期架构（如 `linux/amd64` / `linux/arm64`）。
3. **运行冒烟**：在目标架构容器启动后，健康检查通过、核心登录与只读查询正常。

### 何时重新审视本决策（Review Triggers）
- 当定制化改动比例超过上游核心代码 **30%**，同步上游成本明显高于独立维护时；
- 当项目引入无法通过 `buildx` 模拟或交叉编译的**重型平台专有原生依赖（JNI / C++ 扩展）**，需改用原生 ARM64 Runner 独立构建时。
