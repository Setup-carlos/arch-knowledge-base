# Android Termux 文件提交 GitHub 操作手册

- 版本：V1.0
- 更新日期：2026-12-21
- 适用环境：Android / Termux / Git / GitHub CLI
- 仓库：Setup-carlos/arch-knowledge-base
- 本地路径：~/projects/arch-knowledge-base

## 1. 首次配置（仅执行一次）

```bash
pkg install git gh
gh auth login
gh auth setup-git
git config --global core.quotepath false
termux-setup-storage
```

登录选择 GitHub.com、HTTPS，按提示完成授权。Git 提交身份需配置 user.name 和 user.email。已有认证和仓库无需重复初始化。新设备可使用 gh repo clone Setup-carlos/arch-knowledge-base 克隆仓库。

## 2. 日常文件上传

先将文件下载至 Android Download 目录。进入仓库并检查状态：

```bash
cd ~/projects/arch-knowledge-base
git status -sb
git pull --ff-only
ls -lh ~/storage/downloads/
```

若同步失败或存在意外修改，先处理，不要强制覆盖。

以书籍 PDF 为例（文件名按实际情况替换）：

```bash
mkdir -p references/books
cp -i ~/storage/downloads/系统架构设计师教程第二版.pdf references/books/
ls -lh references/books/
git add -- references/books/系统架构设计师教程第二版.pdf
git diff --cached --stat
git status
```

确认暂存区仅包含预期文件后：

```bash
git commit -m "docs: add architecture textbook" && git push
```

## 3. 验证

```bash
git status
git log -1 --oneline
gh repo view --web
```

预期：working tree clean，分支与 origin/main 同步，GitHub 页面存在目标文件。必要时执行 git fetch origin 再检查状态。

## 4. Git 数据流

工作区 → git add → 暂存区 → git commit → 本地仓库 → git push → GitHub。

push 传输提交，而不是工作区或暂存区文件。

## 5. 常见故障

| 现象 | 原因及处理 |
| --- | --- |
| No command 。 git found | 粘贴时混入中文标点，重新输入 git add |
| Untracked files | 文件未暂存，执行 git add -- 文件路径 |
| Changes to be committed | 已暂存，执行 git commit 后再 push |
| Everything up-to-date | 无新提交需要推送，不代表新文件已上传 |
| 中文路径显示八进制转义 | git config --global core.quotepath false |
| Repository not found | 检查 gh auth status、git remote -v 及仓库权限 |
| Unable to add remote origin | origin 已存在，检查地址，不重复添加 |
| non-fast-forward | 先 fetch 并检查分支差异，不使用强制推送 |
| Permission denied / 文件不存在 | 检查 Android 存储授权和实际文件名 |

## 6. 文件分类与安全

- docs/：操作手册、技术文档。
- references/books/：具有合法存储权限的学习资料。
- GitHub 普通 Git 单文件上限为 100 MiB；较大文件评估 Git LFS 及其配额成本。
- 不提交 Token、SSH 私钥、密码、企业敏感文件。
- 版权资料仅在合法授权范围内私人存储，不公开传播。
- Git 仓库保存在 Termux 私有目录；公共存储仅用于文件交换。
- 不使用 git add . 盲目暂存全部文件，不使用 git push --force 解决同步问题。

## 7. 维护规则

每次实际操作发现新问题时，更新本手册对应章节并记录版本及日期。修改后检查 diff、提交、推送。不要在文档中记录认证密钥。

## 8. 官方参考

- https://github.com/termux/termux-app
- https://cli.github.com/manual/
- https://git-scm.com/docs
- https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github

## 9. 变更记录

| 版本 | 日期 | 内容 |
| --- | --- | --- |
| V1.0 | 2026-12-21 | 基于实际 Termux 上传 PDF 的操作与故障整理初版 |
