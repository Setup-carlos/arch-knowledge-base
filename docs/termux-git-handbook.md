# Termux 上的 Git 与 GitHub

**日常操作手册 · V1.2 · 2026-12-21**　适用于 Android、Termux、Bash，示例分支为 `main`。

[日常提交](#日常提交) · [推送后找不到文件](#推送后找不到文件) · [多端同步](#多端同步) · [首次配置](#首次配置) · [仓库管理](#仓库管理) · [分支与协作](#分支与协作) · [Lazygit](#lazygit) · [故障与撤销](#故障与撤销)

## 日常提交

**用法**　已有仓库且允许直接更新 `main` 时，分段执行。任一步报错就停下。只想同步平板，完成第一步即可。

### 1. 核对目标，再同步

```bash
cd ~/projects/arch-knowledge-base &&
git status -sb &&
git remote get-url origin &&
git remote get-url --push --all origin &&
gh repo view Setup-carlos/arch-knowledge-base --json nameWithOwner,visibility
```

确认拉取地址和所有推送地址都指向上面的仓库。`PUBLIC` 表示任何人都可阅读。仓库可见性与文件能否公开发布要分别确认。不要分享含凭据的远程地址截图。

若 `main` 跟踪 `origin/main`，本地没有改动和领先提交，可以快进同步。已有修改时先看[状态表](#推送后找不到文件)，有 `ahead` 或拉取失败时看[多端同步](#多端同步)。

```bash
git pull --ff-only
```

### 2. 改文件，检查暂存内容

编辑并保存 `README.md` 后执行下列命令。要从平板导入文件，改走 [Android 文件导入](termux-github-workflow.md)，完成后直接回到第 3 步。

```bash
git diff -- README.md
git add -- README.md
git diff --cached --stat
git diff --cached
```

`git diff` 默认只显示已跟踪文件的未暂存修改。首次新增文件时，先 `add` 再看 `--cached`。按 `q` 退出分页。**检查整个暂存区**，误选的文件可用 `git restore --staged -- 文件名` 取消暂存，保留本地内容。

### 3. 提交后，审查即将发布的历史

确认暂存区只有预期变更。把提交说明换成本次实际改动。

```bash
git commit -m "docs: update README"
```

**已经提交过的文件，从这里继续。**

```bash
git fetch origin &&
git rev-list --left-right --count HEAD...origin/main &&
git log --oneline --name-status origin/main..HEAD
```

刚创建一个提交，通常显示 `1  0`，左边是本地独有数，右边是远端独有数。逐个核对提交和路径，必要时用 `git log -p origin/main..HEAD` 查看文本变化。**即使最后一版删掉某个文件，前面的提交也可能包含它。** 数量或内容有疑问就暂停，右侧大于零先看[多端同步](#多端同步)。

### 4. 推送并验收

仅当当前分支是 `main`、本地有待发布提交、远端独有数为零且内容已核对时执行。

```bash
git push origin main &&
git fetch origin &&
git rev-list --left-right --count HEAD...origin/main &&
git status -sb
```

预期计数为 `0  0`，表示两端提交一致。状态下方无文件表示本地没有待处理的改动。最后在 GitHub 的 `main` 分支打开目标文件，或用 `git show origin/main:README.md` 查看远端记录中的文本。导入二进制文件时按[文件核验步骤](termux-github-workflow.md#核验远端文件)检查。

## 推送后找不到文件

**先执行 `git status -sb`，判断文件停在哪一步。** `Everything up-to-date` 只说明这次推送没有需要更新的引用。若有合并或变基冲突，先按[多端同步](#多端同步)处理。

```mermaid
flowchart TD
    A{"目标文件有改动吗？"}
    A -->|有| B{"已暂存需要的内容吗？"}
    B -->|否| C["核对修改，再 git add"]
    C --> D["检查暂存区，再 git commit"]
    B -->|是| D
    A -->|没有| E["获取远端记录，检查提交数"]
    D --> E
    E -->|仅本地领先| F["审查后推送"]
    E -->|其他情况| G["按多端同步表处理"]
```

![从工作区经暂存区、本地提交到 GitHub，fetch 只更新本地远程跟踪记录](assets/git-four-areas.svg)

短状态的第一列表示暂存区相对上次提交的变化，第二列表示工作区相对暂存区的变化。`??` 表示未跟踪。下表用 `·` 标出实际输出中的空格。

| 看到什么 | 下一步 |
| --- | --- |
| `?? note.md` | 新文件还未跟踪，确认内容后 `git add -- note.md` |
| `·M note.md` | 修改未暂存，先用 `git diff` 阅读 |
| `A·` 或 `M·` | 已暂存，检查 `git diff --cached` 后提交 |
| `MM note.md` | 暂存后又改过。比较两次 diff，要纳入新改动就再次 `add` |
| `ahead 1` | 已有本地提交，按第 3 步检查历史，无需重复提交 |
| 没有文件也没有领先提示 | 检查 `git branch -vv`、推送目标和 `git log -1 -- 文件名` |

**自测**　把端口从 8080 改成 8081 后暂存，又改成 8082，直接提交并推送。GitHub 会看到哪个值？

<details>
<summary>查看答案和验证方法</summary>

GitHub 收到 8081。工作区仍是 8082，状态为 `·M`。执行 `git diff` 可看到 8081 到 8082 的变化，此时 `git diff --cached` 为空。

</details>

## 多端同步

当平板、电脑或 GitHub 网页都改过 `main`，先在本地 `main` 上刷新记录。`origin/main` 是本地上次获取的远端位置。`fetch` 不改动工作区。

```bash
git fetch origin &&
git rev-list --left-right --count HEAD...origin/main &&
git log --oneline --left-right HEAD...origin/main
```

| 左为本地，右为远端 | 工作区干净时的处理 |
| --- | --- |
| `0  0` | 已同步 |
| `0  2` | 仅远端领先，执行 `git pull --ff-only` |
| `1  0` | 仅本地领先，审查后推送 |
| `1  2` | 两端各有新提交，按下图处理 |

```mermaid
flowchart TD
    A{"本地独有提交已共享吗？"}
    A -->|已共享或不确定| B["保留历史，按协作约定合并"]
    A -->|未共享且工作区干净| C["git rebase origin/main"]
    C --> D{"有冲突吗？"}
    D -->|没有| E["复查差异和待推送历史"]
    D -->|有| F{"能确认正确内容吗？"}
    F -->|能| G["编辑后暂存，再继续变基"]
    G --> D
    F -->|不能| H["git rebase --abort"]
```

- **继续变基**　用 `git status` 找出冲突文件，编辑并移除冲突标记。逐个执行 `git add -- 文件名`，再执行 `git rebase --continue`。完成后从日常提交第 3 步的 `fetch` 开始复查。
- **保留历史**　团队允许合并提交时，执行 `git merge origin/main`。有冲突则解决、暂存，再执行 `git merge --continue`。要放弃本次合并，用 `git merge --abort`。
- **推送被拒绝**　重新获取远程状态，不要用强制推送覆盖其他设备的工作。

## 首次配置

已完成认证的设备可跳过。新设备执行下列命令，选择 GitHub.com、HTTPS 和浏览器授权。

```bash
pkg install git gh
gh auth login
gh auth setup-git
gh auth status
mkdir -p ~/projects
git config --global init.defaultBranch main
git config --global core.quotepath false
```

Git 提交署名和 GitHub 登录分别配置。下列命令适用于个人设备，执行前换成自己的署名和 GitHub 提供的 noreply 邮箱或已验证邮箱。多账号设备可在各仓库内去掉 `--global` 分别设置。

```bash
git config --global user.name "你的署名"
git config --global user.email "你的提交邮箱"
```

把仓库放在 Termux 的 `~/projects` 下。不要把 `~/.config/gh`、私钥、令牌或企业内部数据放进仓库。

## 仓库管理

已有本地副本时直接进入目录。首次在平板上使用这个仓库时执行一次克隆。

```bash
cd ~/projects && gh repo clone Setup-carlos/arch-knowledge-base
```

<details>
<summary>从零创建另一个私有练习仓库</summary>

仅当本地与 GitHub 都没有同名项目时执行。任一步失败，先检查当前目录及远程仓库是否已经创建。

```bash
cd ~/projects &&
mkdir git-practice &&
cd git-practice &&
git init -b main &&
printf '# Git practice\n' > README.md &&
git add -- README.md &&
git commit -m "docs: initialize practice" &&
gh repo create git-practice --private --source=. --remote=origin --push
```

若远程仓库已建且为空，本地已有首个提交但没有 `origin`，用 `git remote add origin 仓库地址` 关联，再执行 `git push -u origin main`。若远端已有提交，先克隆到独立目录再复制所需文件。

</details>

## 分支与协作

主分支受保护或需要他人审阅时，先完成日常步骤 1，从已同步的 `main` 创建分支。

```bash
git switch -c docs/update-guide
```

仅在新分支上执行第 2、3 步，与目标分支 `origin/main` 比较。把第 4 步替换为以下操作，确认推送后再创建拉取请求（PR）。

```bash
git push -u origin HEAD &&
gh pr create --base main --fill
```

提交 PR 后用 `gh pr diff` 复查差异。用 `gh pr status` 查看进度。合并后，确认没有未保存的改动，再运行 `git switch main && git pull --ff-only`。

## Lazygit

可选。用 `pkg search lazygit` 确认软件源提供后，执行 `pkg install lazygit`，进入仓库运行 `lazygit`。先在练习仓库试用。

| 目标 | 默认操作与检查 |
| --- | --- |
| 暂存 | 文件面板选择文件，按 `Space`，核对暂存差异 |
| 提交 | 按 `c` 填写说明，确认提交列表出现新记录 |
| 推送 | 核对分支与待推送历史后按大写 `P`，再用第 4 步的 fetch 与计数命令核验 |
| 查看帮助或退出 | `?` 查看当前版本按键，`q` 返回或退出 |

## 故障与撤销

| 情况 | 建议 |
| --- | --- |
| `not a git repository` | 用 `pwd` 检查所在目录，再进入仓库 |
| `Repository not found` | 核对 `gh auth status`、`git remote -v` 和仓库权限 |
| `origin already exists` | 核对已有地址，不要重复添加 |
| 中文路径显示为数字转义 | `git config --global core.quotepath false` |
| 缺少 `libcrypto` | 备份后检查 Termux 软件源，执行 `pkg update && pkg upgrade` |
| 想取消暂存 | `git restore --staged -- 文件名` 保留本地改动 |
| 想丢弃未暂存改动 | 先备份并检查 `git diff`。`git restore -- 文件名` 会覆盖工作区内容 |
| 撤销已共享的普通提交 | `git revert 提交号` 创建反向提交，审查后推送。旧内容仍在历史中 |

<details>
<summary>命令速查与可选快捷方式</summary>

| 目标 | 命令 |
| --- | --- |
| 分支与跟踪关系 | `git branch -avv` |
| 提交图、单次变更 | `git log --oneline --graph --all`、`git show 提交号` |
| 已跟踪文件、单文件历史 | `git ls-files`、`git log -- 文件名` |
| 重命名、删除已跟踪文件 | `git mv 原名 新名`、`git rm -- 文件名`，会暂存变更 |
| 定位本地历史位置 | `git reflog` |
| 列出仓库、打开网页 | `gh repo list`、`gh repo view --web` |
| 克隆、派生项目 | `gh repo clone OWNER/REPO`、`gh repo fork OWNER/REPO --clone` |

把文件名和提交号替换为实际值。含空格的路径用双引号包住。常用命令可按需缩写。

```bash
git config --global alias.st "status -sb"
git config --global alias.lg "log --oneline --graph --all"
```

</details>

## 参考与维护

[Git 状态](https://git-scm.com/docs/git-status) · [提交计数](https://git-scm.com/docs/git-rev-list) · [变基](https://git-scm.com/docs/git-rebase) · [GitHub CLI](https://cli.github.com/manual/) · [Lazygit](https://github.com/jesseduffield/lazygit) · [返回知识库](../README.md)

修改示例时，在练习仓库验证成功路径和失败分支，再更新本页。文件导入细节由专项手册维护。

| 版本 | 日期 | 变更 |
| --- | --- | --- |
| V1.2 | 2026-12-21 | 日常操作前置，增加待推送历史审查、四种同步状态和远端验收 |
| V1.1 | 2026-12-21 | 增加快速导航、SVG、流程图与 Lazygit 验收 |
| V1.0 | 2026-12-21 | 建立日常 Git 与 GitHub 操作手册 |
