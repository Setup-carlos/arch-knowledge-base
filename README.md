# 系统架构师工程知识库

从一个真实问题开始，用可复现的实验检验架构判断。以《系统架构设计师教程（第 2 版）》为教材索引，按能力查找工程案例。

**[开始一课](docs/ansible-playbook-lab.md)　·　[按能力选题](00-meta/progress.md#按能力选题)　·　[十步分析](00-meta/progress.md#十步分析)　·　[提交成果](docs/termux-git-handbook.md#日常提交)**

## 先做一个小实验

同一份配置连续部署两次，第二次为什么应该没有变化？如果第二次显示 `changed=0`，能否断定服务已经采用新配置？

[打开 Ansible 实验](docs/ansible-playbook-lab.md) · 用本地临时目录复现首次写入、重复执行、拒绝无效配置和恢复。无需连接真实服务器。

## 能力地图

![十项能力，从计算机基础到架构治理](docs/assets/architecture-map.svg)

[每项能力的练习与验收证据](00-meta/progress.md#按能力选题) · [学习闭环](00-meta/progress.md#学习闭环) · [成果如何关联](00-meta/progress.md#成果归档)

## 选择交付物

| 当下要解决的问题 | 入口 |
| --- | --- |
| 如何用六个问题说清一项技术？ | [知识卡](templates/concept-note.md) |
| 如何证明故障根因或优化效果？ | [工程案例](templates/case-study.md) |
| 如何解释为什么选这个方案？ | [架构决策记录 ADR](templates/adr-template.md) |
| 如何在平板上提交或处理分叉？ | [Termux Git 手册](docs/termux-git-handbook.md) |
| 如何导入并核对 Android 文件？ | [文件导入](docs/termux-github-workflow.md) |

公开前逐条检查待推送提交、图片与附件。只发布有权公开的内容。个人成绩、内部地址、令牌和生产日志留在受控环境。

<details>
<summary>教材与仓库目录</summary>

以下按用途规划。部分目录在首篇内容提交后才会出现在 GitHub。

| 路径 | 用途 |
| --- | --- |
| `docs/` | 操作手册与配图 |
| `00-meta/` | 术语表、技术演进与学习路径 |
| `01-foundations/` | 基础知识（第 1 至 6 章） |
| `02-architecture-core/` | 架构核心（第 7 至 11 章） |
| `03-domain-practices/` | 领域实践（第 12 章起） |
| `04-labs-and-adr/` | 架构决策、源码分析与实验记录 |
| `05-derived-skills/` | AI、现代数据栈、DevOps 与 FinOps |
| `templates/` | 知识卡、决策和案例模板 |

</details>

<details>
<summary>维护约定与原有演进路线</summary>

按任务选择一个模板，复制到对应主题目录，替换示例和占位符。实测结果附版本、输入和证据，未验证的判断标为假设。已有主题优先更新原文，跨文档使用相对链接。

提交前按 [写入规范](AGENTS.md) 检查元数据，点开改动涉及的图片和链接。现有 `validate-kb` 只检查 01 至 05 目录中 Markdown 的五个字段标记，未检查字段值、链接和操作结果。

## 演进路线

- [ ] **0 → 1**：跑通仓库结构、模板、CI 校验，完成第 1 章卡片
- [ ] **1 → 5**：覆盖第 5~10 章与第 19 章大数据，沉淀至少 5 篇真实 ADR
- [ ] **5 → 10**：打通云原生/微服务/安全/通信，产出 2~3 份完整架构方案

</details>

## 工程流水线与元数据
- [工程流水线与元认知宪章](docs/engineering-pipeline.md)
- [核心术语表](00-meta/glossary.md)
- [教材 vs 现代工程对照](00-meta/tech-evolution.md)
