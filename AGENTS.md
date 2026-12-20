# AGENTS.md

本仓库为个人系统架构知识库，供人工阅读与 AI 辅助检索/审校。

## 写入规范
1. 新增或修改知识点笔记时，必须遵循 `templates/concept-note.md` 的 YAML frontmatter（含 `title`、`chapter`、`status`、`tags`、`updated`）。
2. 禁止大段照抄教材原文；用工程化语言重写，并在“时代差异”中标明现代替代实践。
3. 引用仓库内其他文档时，一律使用相对路径。
4. 涉及真实项目权衡时，优先新建 ADR（`04-labs-and-adr/adr/YYYYMMDD-xxx.md`），而不是把决策混入概念卡片。
