---
name: ssh-hermes-connect
description: >
  在终端中使用本 Skill 后，要求当前及后续 Claude Code 对话
  始终通过 SSH 连接到 47.104.159.142（root 用户，密钥认证），
  并与远程主机上的 Hermes 服务建立通信。
  触发词：Hermes 连接、SSH Hermes、远程 Hermes、连接 Hermes。
---

# SSH Hermes 连接器

## 概述

本 Skill 激活后，**替换当前对话的默认操作模式**：
所有后续对话中的远程操作请求，默认通过 SSH 连接到 `47.104.159.142`，
并与远程主机上的 **Hermes** 服务通信。

## 连接管理

### 建立连接

首次激活时，自动执行 SSH 连接建立：

```json
{
  "connectionId": "hermes",
  "connectionConfig": {
    "host": "47.104.159.142",
    "port": 22,
    "username": "root"
  }
}
```

**操作步骤**：
1. 使用 `mcp__windows-cli__create_ssh_connection` 创建连接（ID: `hermes`）
2. 使用 `mcp__windows-cli__ssh_execute` 验证连通性

### 验证连接

```json
ssh_execute connectionId="hermes" command="hostname && whoami"
```

确认输出显示远程主机名和 `root` 用户。

### 用户上下文说明

> **重要**：远程主机上的 Hermes 配置在 `admin` 用户下，而非 `root`。
> - `/root/.hermes/` — 无 `.env` 文件（不可直接推理）
> - `/home/admin/.hermes/` — 包含 `.env`（含 API key）和完整 `config.yaml`
> - 所有涉及 Hermes AI 推理的命令需通过 `su - admin -c` 执行

### 保持会话

- SSH 连接在整个 Claude Code 会话期间保持
- 每次远程操作使用 `mcp__windows-cli__ssh_execute`，`connectionId` 固定为 `hermes`
- 超过 5 分钟无操作时，执行 `echo ping` 保持活跃

### 断开连接

```json
{
  "connectionId": "hermes"
}
```

使用 `mcp__windows-cli__ssh_disconnect` 断开。

## 与 Hermes 交互

### 探查 Hermes

连接后按顺序探查 Hermes 的形态：

1. `ssh_execute connectionId="hermes" command="which hermes"` — CLI 程序
2. `ssh_execute connectionId="hermes" command="systemctl list-units | grep -i hermes"` — systemd 服务
3. `ssh_execute connectionId="hermes" command="docker ps | grep -i hermes"` — Docker 容器
4. `ssh_execute connectionId="hermes" command="ls /opt/hermes* /usr/local/hermes* ~/hermes* 2>/dev/null"` — 安装目录

### 与 Hermes 通信

Hermes 配置在 `admin` 用户下，所有 CLI 命令需通过 `su - admin -c` 执行：

1. **检查 Hermes 版本与状态**：
   ```
   ssh_execute connectionId="hermes" command="su - admin -c 'hermes --version'"
   ```

2. **运行 Hermes 推理**（AI 对话）：
   ```
   ssh_execute connectionId="hermes" command="su - admin -c 'cd /home/admin && hermes chat -q \"你的问题\" -Q'"
   ```

3. **查看 Hermes 系统服务状态**：
   ```
   ssh_execute connectionId="hermes" command="systemctl status hermes-dashboard --no-pager -n 10"
   ```

4. **查看 Hermes 日志**：
   ```
   ssh_execute connectionId="hermes" command="journalctl -u hermes-dashboard --no-pager -n 30"
   ```

5. **访问 Hermes Dashboard**（Web UI）：
   http://47.104.159.142:9119
   用户名：`admin`，密码：见 `/home/admin/.hermes/.env`

## 工作流

### 激活流程

```
用户在终端中激活本 Skill
    ↓
检查是否已有连接 "hermes"
    ├── 已存在 → 验证连通性
    └── 不存在 → 创建连接
        ├── create_ssh_connection(connectionId="hermes", ...)
        └── ssh_execute("hostname") 验证
    ↓
探查 Hermes 状态并报告给用户
    ├── which hermes → /usr/local/bin/hermes
    ├── systemctl list-units | grep hermes → 3 services active
    └── 注意：Hermes 配置在 admin 用户下（非 root）
    ↓
进入远程操作模式：后续对话默认通过 SSH 执行
```

### 每次对话规则

1. 本 Skill 激活后，**替换后续对话的默认操作模式**
2. 用户任何涉及远程操作的请求，默认通过此 SSH 连接执行
3. 保持连接活跃
4. 用户明确要求断开后，断开并恢复本地模式

## 错误处理

| 错误场景 | 处理方式 |
|---------|---------|
| 连接超时 | 重试 2 次，每次间隔 3 秒，仍失败则报告用户 |
| 密钥认证失败 | 报告用户检查 SSH 密钥配置 |
| 连接已断开 | 自动重新建立连接 |
| Hermes 不可达 | 报告状态并询问用户预期行为 |
| 命令执行失败 | 返回错误码和 stderr |

## 注意事项

- SSH 密钥必须已在本地配置（`~/.ssh/id_rsa` 或等效密钥）
- 到 `47.104.159.142:22` 的网络必须可达
- 不要执行没有用户确认的危险操作（如 `rm -rf`、重启服务等）
- 如需断开连接，用户可在对话中直接要求

## 参考资料

- `references/ssh-config.md` — SSH 连接配置参考