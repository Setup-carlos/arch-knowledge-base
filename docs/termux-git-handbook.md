# Termux Git 与 GitHub 日常操作手册

- 版本：V1.1
- 更新日期：2026-12-21
- 环境：Android / Termux / Bash / Git / GitHub CLI
- 工作空间：`~/projects`
- 示例仓库：`Setup-carlos/arch-knowledge-base`

本文是日常 Git 操作 SOP。Android 文件导入及 PDF 上传详见 [文件上传手册](termux-github-workflow.md)。

## 快速入口

| 我要做什么 | 阅读章节 |
| --- | --- |
| 每天修改并上传文件 | [日常提交](#3-日常提交标准流程) |
| 创建或克隆仓库 | [仓库管理](#2-仓库管理) |
| 不想记太多命令 | [交互式 Git](#8-termux-交互式-git可选) |
| 推送失败或发生冲突 | [故障速查](#9-故障速查) |

## 1. 首次配置

已有 Git 和 GitHub 认证的设备跳过本节。

```bash
pkg install git gh
git --version
gh --version
git config --global user.name "Setup-carlos"
git config --global user.email "你的GitHub邮箱"
git config --global init.defaultBranch main
git config --global core.quotepath false
git config --global pull.ff only
gh auth login
gh auth setup-git
gh auth status
mkdir -p ~/projects
```

邮箱替换为自己的已验证邮箱或 GitHub noreply 邮箱。登录选择 GitHub.com、HTTPS、浏览器授权。不要在命令、文档或仓库中保存 Token。设备应启用屏幕锁；gh 在无系统凭据存储时可能将凭据保存于配置文件。

## 2. 仓库管理

### 克隆已有仓库

```bash
cd ~/projects
gh repo clone Setup-carlos/arch-knowledge-base
cd arch-knowledge-base
git remote -v
git status -sb
```

已有本地副本时直接进入目录，不重复克隆。

### 新建仓库（示例，按需执行）

```bash
cd ~/projects
mkdir demo && cd demo && git init -b main
```

确认当前目录正确且初始化成功，再执行：

```bash
printf '# Demo\n' > README.md
git add -- README.md
git commit -m "docs: initialize project"
gh repo create demo --private --source=. --remote=origin --push
```

仅适用于尚未存在同名远程仓库、尚未配置 origin 的新项目。已有远程空仓库时，使用 git remote add origin URL（若 origin 已存在则检查并按需 set-url），然后 git push -u origin main。远程已有历史时优先克隆后复制本地文件。

### GitHub 常用命令

| 操作 | 命令 |
| --- | --- |
| 列出仓库 | gh repo list |
| 交互式创建仓库 | gh repo create |
| 克隆开源项目 | gh repo clone OWNER/REPO |
| Fork 并克隆 | gh repo fork OWNER/REPO --clone |
| 查看仓库 | gh repo view |
| 浏览器打开 | gh repo view --web |
| 查看认证 | gh auth status |

## 3. 日常提交标准流程

```mermaid
flowchart TD
 A[进入项目目录] --> B[git status]
 B --> C{工作区干净?}
 C -->|否| D[检查并处理已有修改]
 C -->|是| E[git pull --ff-only]
 E --> F{同步成功?}
 F -->|否| G[停止并排查]
 F -->|是| H[编辑或复制文件]
 H --> I[git add]
 I --> J[检查暂存内容]
 J --> K[git commit]
 K --> L[git push]
 L --> M[验证远程文件]
```

> 已有待提交修改时，不要为了同步而丢弃文件。先审查并保存修改，再决定如何整合远程历史。


```bash
cd ~/projects/arch-knowledge-base
git status -sb
git pull --ff-only
```

先检查工作区，若存在意外修改或 pull 失败，停止并处理。同步后编辑目标文件，例如 README.md：

```bash
git diff
git add -- README.md
git diff --cached
git status
```

确认所有暂存内容符合预期后：

```bash
git commit -m "docs: update README" && git push
```

验证：

```bash
git status -sb
git log -1 --oneline
gh repo view --web
```

首次推送新分支使用 git push -u origin HEAD。不要盲目 git add .；二进制文件用 git diff --cached --stat 检查路径和变更规模。

## 4. Git 核心运行机制

![Git 四区架构图](assets/git-four-areas.svg)

| 比较对象 | 命令 |
| --- | --- |
| 工作区与暂存区（已跟踪文件） | `git diff` |
| 暂存区与 HEAD | `git diff --cached` |
| 本地 HEAD 与远程追踪分支 | `git log --left-right HEAD...origin/main` |

远程追踪分支是本地记录，先 fetch 才能获取最新远程状态。

- add：将指定内容加入索引。
- commit：根据暂存区创建本地提交。
- push：推送提交及相关对象，不直接上传工作区或暂存区。
- fetch：更新远程追踪引用，不直接修改工作区。
- pull --ff-only：获取远程更新，仅允许快进整合，分叉时停止。

## 5. 日常命令速查

| 操作 | 命令 |
| --- | --- |
| 当前状态 | git status -sb |
| 未暂存差异 | git diff |
| 已暂存差异 | git diff --cached |
| 提交历史 | git log --oneline --graph --all |
| 查看某次提交 | git show COMMIT |
| 查看远程地址 | git remote -v |
| 获取远程更新 | git fetch --prune origin |
| 查看分支 | git branch -avv |
| 查看已跟踪文件 | git ls-files |
| 文件历史 | git log -- PATH |
| 重命名文件 | git mv OLD NEW |
| 删除已跟踪文件 | git rm -- PATH |

重命名、删除后均需审查、commit、push。PATH、COMMIT、OLD、NEW 等为占位符，替换为实际值；包含空格的路径使用引号。

## 6. 分支与 PR

多人协作或较大修改优先使用分支。确保 main 干净且同步后：

```bash
git switch main
git pull --ff-only
git switch -c docs/update-guide
```

编辑文档，按第 3 节暂存并提交，然后：

```bash
git push -u origin HEAD
gh pr create --base main --fill
gh pr status
```

在 GitHub 审查并合并 PR 后，切回 main 并拉取最新版本。个人小型文档仓库可按现有规则直接提交 main；受保护分支必须遵循保护规则。

## 7. 撤销与冲突处理

| 场景 | 操作 |
| --- | --- |
| 取消暂存但保留修改 | git restore --staged -- PATH |
| 放弃未暂存的修改 | git restore -- PATH |
| 撤销已共享的提交 | git revert COMMIT |
| 查看引用变动历史 | git reflog |
| 放弃正在进行的合并 | git merge --abort |
| 放弃正在进行的变基 | git rebase --abort |

restore 会丢弃指定的未暂存修改，执行前检查 diff 并备份。revert 会创建反向提交，审查后再推送。不要使用 reset --hard、clean -fd 或强制推送作为默认修复手段。

### 多设备分叉

```mermaid
flowchart TD
 A[git fetch origin] --> B[检查本地与远程提交]
 B --> C{分支关系}
 C -->|仅远程领先| D[git pull --ff-only]
 C -->|仅本地领先| E[审查后 git push]
 C -->|双方分叉| F[判断本地提交是否已共享]
 F -->|未共享且工作区干净| G[可选择 rebase]
 F -->|已共享| H[按团队规范合并]
 G --> I{发生冲突?}
 I -->|是| J[解决冲突或 abort]
 I -->|否| E
 J -->|解决并继续完成| E
```


```bash
git fetch origin
git status -sb
git log --oneline --left-right HEAD...origin/main
```

先判断本地与远程各自的提交。仅在工作区干净且确认本地独有提交尚未共享时，可选择 git rebase origin/main。遇到冲突，编辑冲突文件、git add -- PATH、git rebase --continue；不确定则 git rebase --abort。已共享历史应采用团队约定的合并流程。

## 8. Termux 交互式 Git（可选）

```bash
pkg search lazygit
pkg install lazygit
cd ~/projects/arch-knowledge-base
lazygit
```

使用方向键选择文件，Space 暂存，c 提交，P 推送，p 拉取，? 查看当前版本快捷键，q 退出。软件包是否可用取决于当前软件源。Lazygit 不改变 Git 的底层机制。

### Lazygit 实操验收

| 步骤 | 操作 | 验收 |
| --- | --- | --- |
| 1 | 修改一个测试文档并打开 lazygit | 文件面板显示修改 |
| 2 | 选中文件，按 Space | 文件进入暂存区 |
| 3 | 检查差异，按 c 输入提交说明 | 出现新提交 |
| 4 | 按 P 推送 | 无推送错误 |
| 5 | 退出后执行 git status -sb | 无意外修改或未推送提交 |

快捷键以当前版本帮助为准。先在测试分支练习。

可选快捷命令：

```bash
git config --global alias.st "status -sb"
git config --global alias.lg "log --oneline --graph --all"
```

## 9. 故障速查

| 现象 | 处理 |
| --- | --- |
| not a git repository | pwd，进入正确仓库目录 |
| Untracked files | git add -- PATH |
| Changes to be committed | 审查后 git commit |
| Everything up-to-date | 检查是否漏掉 commit |
| 中文文件名转义 | git config --global core.quotepath false |
| Repository not found | 检查认证、远程地址、仓库权限 |
| origin already exists | git remote -v，不重复添加 |
| non-fast-forward | fetch 并分析分叉，禁止盲目强推 |
| 缺少 libcrypto 等动态库 | 检查 Termux 软件源，备份后 pkg update && pkg upgrade |

## 10. 安全与长期维护

- 仓库放在 Termux 私有目录，Android 公共存储仅用于文件交换。
- 不提交密码、Token、SSH 私钥、企业敏感代码或未获授权的资料。
- 提交前检查 git status 和 git diff --cached。
- 多端编辑前先同步，避免并发修改同一文件。
- 提交信息使用 docs、feat、fix、refactor、chore 等类型，描述实际变更。
- 普通 Git 不适合频繁更新的大型二进制资产；详见文件上传手册。
- 每次发现新问题，先验证解决方案，再更新对应章节和变更记录，不重复创建手册。

## 11. 官方参考

- [Git 文档](https://git-scm.com/docs)
- [GitHub CLI 手册](https://cli.github.com/manual/)
- [Termux](https://github.com/termux/termux-app)
- [Lazygit](https://github.com/jesseduffield/lazygit)

## 12. 变更记录

| 版本 | 日期 | 内容 |
| --- | --- | --- |
| V1.0 | 2026-12-21 | 建立日常 Git/GitHub 操作 SOP，与文件上传手册分工 |
| V1.1 | 2026-12-21 | 增加快速导航、SVG 四区架构图、提交与分叉流程图、Lazygit 验收步骤 |
