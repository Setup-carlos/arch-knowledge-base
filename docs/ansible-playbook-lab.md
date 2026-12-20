# 第 06 课 · 用 Playbook 验证配置幂等性

[学习路径](../00-meta/progress.md) · [动手实验](#动手实验) · [验收](#验收) · [如何复盘](#如何复盘)

| 课程卡 | 内容 |
| --- | --- |
| 位置 | Ansible 专项第 06 课，共 30 课。序号只表示课程顺序。 |
| 先修 | 能辨认 Inventory、连接方式、临时命令和模块参数 |
| 建议用时 | 分三次完成。读图与预测 30 分钟，实验 60 分钟，恢复与复盘 30–60 分钟。 |
| 核心问题 | 重复执行为什么没有变化？校验失败时，旧配置是否还在？ |
| 交付 | 两次正常运行摘要、失败前后的文件对比、恢复结果和一个反例 |

## 读懂执行边界

Playbook 是一组 Play。每个 Play 选择主机并列出任务，Task 调用模块处理一项资源。下面的 YAML 最外层是列表，`hosts` 决定范围，`tasks` 是任务列表，`copy` 下的键值描述目标文件。

| 前五课 | 在本实验中的作用 |
| --- | --- |
| 01 系统架构 | 控制端与目标端在同一台实验机，只管理一份模拟文件。 |
| 02 Inventory | `localhost,` 末尾的逗号表示内联主机列表。 |
| 03 SSH | 用本地连接隔离文件行为，远程身份与网络另行测试。 |
| 04 Ad-hoc | 手动读取结果，独立核对声明与真实状态。 |
| 05 Module | `copy` 比较内容与属性，内容需要更新时先校验候选文件。 |

```mermaid
flowchart TD
  A["读取期望配置"] --> B{"内容有变化吗？"}
  B -->|有| C["校验候选文件"]
  C -->|通过| D["替换文件并核对权限"]
  C -->|失败| E["本任务失败，核对旧内容"]
  B -->|无| F{"权限一致吗？"}
  F -->|是| G["无需改变"]
  F -->|否| H["修正权限"]
```

**先预测**　当前文件内容正确，权限却从 `0640` 变成了 `0600`。下一次执行应不应该报告变化？先写下理由，再运行实验。

## 动手实验

在装有 `ansible-core` 的隔离 Linux 实验机上用普通用户执行。以下命令只处理新建临时目录中的单行演示文件，不连接业务主机。每一步都在同一个 Bash 会话中完成。

### 1. 准备目录

```bash
ansible-playbook --version &&
test -x /usr/bin/grep &&
lab=$(mktemp -d) &&
cd "$lab" &&
pwd
```

若上一步未打印新的临时目录，请先停止。确认当前位置后创建 `site.yml`。

```bash
cat > site.yml <<'YAML'
---
- name: Verify one local configuration
  hosts: localhost
  connection: local
  gather_facts: false
  vars:
    workers: 4
  tasks:
    - name: Install a validated demo file
      ansible.builtin.copy:
        content: "workers={{ workers }}\n"
        dest: "{{ playbook_dir }}/worker-demo.conf"
        mode: '0640'
        validate: "/usr/bin/grep -Exq 'workers=[1-9]' %s"
YAML
```

`%s` 是候选文件路径。这里的校验只适用于实验生成的单行输入。真实配置应使用应用自身的完整校验器。`0640` 用引号保留权限写法。

### 2. 先预检，再执行两次

```bash
ansible-playbook -i 'localhost,' site.yml --syntax-check &&
ansible-playbook -i 'localhost,' site.yml --list-hosts &&
ansible-playbook -i 'localhost,' site.yml --check --diff
```

目标应只有 `localhost`。预检仅预测变化，真实环境中的 `--diff` 可能显示敏感内容。

```bash
ansible-playbook -i 'localhost,' site.yml &&
ansible-playbook -i 'localhost,' site.yml &&
stat -c '%a %n' worker-demo.conf &&
cat worker-demo.conf
```

### 3. 拒绝错误输入

先保存旧内容，再故意输入无效值。这一步预期出现失败，单独执行后续核对命令。

```bash
cp worker-demo.conf before.conf &&
ansible-playbook -i 'localhost,' site.yml -e workers=0
```

```bash
cmp before.conf worker-demo.conf && echo "旧内容保持不变"
```

若报错原因与候选文件校验无关，或文件已经改变，先保留输出并排查。单次任务拒绝错误输入并不保证之前的任务会自动回退。

### 4. 权限漂移与恢复

```bash
chmod 0600 worker-demo.conf &&
ansible-playbook -i 'localhost,' site.yml &&
stat -c '%a %n' worker-demo.conf
```

接着发布合法变更，再以默认变量恢复旧配置。重跑验证恢复后的状态。

```bash
ansible-playbook -i 'localhost,' site.yml -e workers=6 &&
grep -Fx 'workers=6' worker-demo.conf &&
ansible-playbook -i 'localhost,' site.yml &&
cmp before.conf worker-demo.conf &&
ansible-playbook -i 'localhost,' site.yml
```

## 验收

以下为预期结果。请按实测单独记录版本、输出与偏差。

| 场景 | 必须看到的结果 |
| --- | --- |
| 全新目录首次写入 | `changed=1`，内容为 `workers=4`，权限为 `640` |
| 无变化重跑 | `changed=0`、`failed=0` |
| 输入 0 | 校验任务失败，`cmp` 确认原内容未变 |
| 仅权限漂移 | 模块修正权限并报告变化，内容保持不变 |
| 6 恢复为 4 | 旧内容比对一致，再执行时 `changed=0` |

### 迁移题

文件显示 `0640`，某个具名用户仍然无法读取。先用 `id`、`namei -l` 和 `getfacl` 检查执行身份、每一级目录的遍历权限和 ACL 有效权限。分别说明 ACL Mask 会限制哪些条目，以及如何用实际服务身份验证读取。不要通过放宽所有人的权限来掩盖问题。

## 如何复盘

| 十步中的环节 | 本课需要给出的判断 |
| --- | --- |
| 01–02 概念与价值 | 明确要保证的是配置文件状态，说明重复部署可能导致的损失。 |
| 03–05 原理与建模 | 在图上指出候选文件何时替换旧文件、权限何时被修正。 |
| 06–07 运行与排障 | 对照四组实验区分配置无效、权限漂移和真正的无变化。 |
| 08 技术选型 | 对比手工复制、临时命令和 Playbook 的审查成本与恢复难度。 |
| 09 架构设计 | 若扩到三台实验节点，先预览目标，单节点试运行，验证服务后再逐台推进。说明何时停止、如何恢复已修改节点。 |
| 10 输出与复测 | 写一份[工程案例](../templates/case-study.md)，保留真实失败输出。下一次改变执行身份或目标路径再验证。 |

**边界**　`changed=0` 只反映模块管理的状态。判断进程是否应用了配置，还要核对进程运行参数和一笔测试请求的结果。本实验不证明远程 SSH、业务服务和多节点发布可用。

[Ansible 官方示例](https://github.com/ansible/ansible-examples) · [copy 模块](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/copy_module.html) · [检查与差异模式](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_checkmode.html)
