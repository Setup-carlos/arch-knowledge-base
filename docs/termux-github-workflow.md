# 从 Android 下载目录导入文件

**专项操作手册 · V1.1 · 2026-12-21**　适用于已在 Termux 中克隆的仓库。

目标是把一份自写的 `架构笔记.md` 从平板复制到 `docs/`，最后确认 GitHub 上的文件与本地一致。PDF 和图片也可按此流程核验。

> **先确认发布范围。** 公开仓库只放可公开分发的内容。检查文件正文、截图、元数据和文件名。私人资料、未获授权公开的教材、密钥和内部数据留在仓库外。

## 先选起点

| 目前在哪里 | 从哪里继续 |
| --- | --- |
| 首次从 Android 读文件 | [授权与定位](#授权与定位) |
| 已有权限，准备导入 | 先完成[主手册第一步](termux-git-handbook.md#日常提交)，再[复制](#复制到仓库) |
| 文件已在仓库里 | [检查与暂存](#检查与暂存)，不必重复复制 |
| 已暂存或已提交 | 直接看[主手册状态表](termux-git-handbook.md#推送后找不到文件) |
| 已推送 | [核验远端文件](#核验远端文件) |

## 授权与定位

首次执行 `termux-setup-storage`，按 Android 提示授权。回到 Termux 查看实际文件名。

```bash
ls -lh "$HOME/storage/downloads/"
```

`~/storage/downloads` 对应共享下载目录。若看不到文件，检查应用是否已将它保存到 Download，以及文件名是否自动附加了 `(1)`。保留仓库在 Termux 私有目录。

## 复制到仓库

完成[主手册第一步](termux-git-handbook.md#日常提交)后，保持在同一个 Termux 会话和仓库根目录。按实际文件名修改前两行。

```bash
src="$HOME/storage/downloads/架构笔记.md"
dst="docs/架构笔记.md"
ls -lh -- "$src"
```

确认选对源文件，再执行下列命令。`cp -i` 遇到同名文件会询问是否覆盖。若不确定，回答 `n` 并停止，换一个目标文件名再复制。

```bash
cp -i -- "$src" "$dst"
```

```bash
src_id=$(git hash-object --no-filters -- "$src") &&
dst_id=$(git hash-object --no-filters -- "$dst") &&
test "$src_id" = "$dst_id" && echo "复制一致"
```

只有看到“复制一致”才继续。若需保留 Markdown 原始换行，先检查仓库的 `.gitattributes` 和 Git 换行配置，不要随意改全局设置。

## 检查与暂存

若跳过了复制步骤或重新打开过 Termux，先回到仓库根目录并设置 `dst="docs/架构笔记.md"`，路径按实际情况填写。执行下方第一条命令时，新文件应看到 `??`，已有文件被修改时通常看到 `M`。

```bash
git status --short -- "$dst"
git add -- "$dst" &&
git diff --cached --stat &&
git status -sb
```

- **文本**　执行 `git diff --cached` 检查本次提交的全部文本。
- **PDF 或图片**　打开本地文件检查内容和大小。差异统计无法展示每一页。超过 100 MiB 的单文件先评估 [Git LFS 与配额](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)。
- **没有变化**　可能已跟踪且内容相同。用 `git ls-files -- "$dst"` 和 `git check-ignore -v -- "$dst"` 区分已跟踪与被忽略，不要直接强制添加。

确认暂存区只包含预期文件，返回[主手册日常提交](termux-git-handbook.md#日常提交)执行第 3、4 步。提交说明可用 `docs: add architecture notes`。若只是 `add` 后就 `push`，GitHub 还收不到新文件。

## 核验远端文件

保持在仓库根目录。确认 `dst` 是本次上传的相对路径，且之后没有再次编辑文件。

```bash
git fetch origin &&
local_id=$(git hash-object --no-filters -- "$dst") &&
remote_id=$(git rev-parse --verify "origin/main:$dst") &&
printf '本地 %s\n远端 %s\n' "$local_id" "$remote_id"
```

| 结果 | 怎么判断 |
| --- | --- |
| 两个编号相同 | 刚获取的 `origin/main` 中，该路径的 Git 对象与本地原始字节对应的对象相同 |
| 远端路径不存在 | 核对分支、大小写、文件名和提交历史，先不要重复上传 |
| 两个编号不同 | 检查文件是否又被改过，或换行、过滤器是否转换了内容。Git LFS 存储指针，需另行核验实际下载的文件 |

若提示 `Permission denied`，检查 Android 存储权限。若出现 `。git` 或找不到命令，删除粘贴时混入的中文标点。推送被拒绝时转到[多端同步](termux-git-handbook.md#多端同步)。

## 参考与维护

[Termux 存储说明](https://github.com/termux/termux-packages/wiki/Termux-file-system-layout) · [git hash-object](https://git-scm.com/docs/git-hash-object) · [返回知识库](../README.md)

| 版本 | 日期 | 变更 |
| --- | --- | --- |
| V1.1 | 2026-12-21 | 以自写笔记演示，增加同名保护、复制和远端对象核验 |
| V1.0 | 2026-12-21 | 整理 Android 文件上传和常见故障 |
