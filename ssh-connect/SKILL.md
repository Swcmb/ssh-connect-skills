---
name: ssh-connect
description: >
  在终端中使用本 Skill 后，要求当前及后续 Claude Code 对话
  始终通过 SSH 连接到 47.104.159.142（root 用户，密钥认证）。
  不涉及 Hermes 交互，仅管理 SSH 远程连接。
  触发词：SSH 连接、远程连接、连接服务器、47.104.159.142、远程主机。
---

# SSH 连接器

## 概述

本 Skill 激活后，**替换当前对话的默认操作模式**：
所有后续对话中的远程操作请求，默认通过 SSH 连接到 `47.104.159.142`。

**与 ssh-hermes-connect 的区别**：本 Skill 仅管理 SSH 连接，
不涉及与 Hermes 的主动交互，适合只需要远程 shell 访问的场景。

## 连接管理

### 建立连接

首次激活时，自动执行 SSH 连接建立：

```json
{
  "connectionId": "remote-host",
  "connectionConfig": {
    "host": "47.104.159.142",
    "port": 22,
    "username": "root"
  }
}
```

**操作步骤**：
1. 使用 `mcp__windows-cli__create_ssh_connection` 创建连接（ID: `remote-host`）
2. 使用 `mcp__windows-cli__ssh_execute` 验证连通性

### 验证连接

```json
ssh_execute connectionId="remote-host" command="hostname && whoami && uptime"
```

确认输出显示远程主机信息。

### 保持会话

- SSH 连接在整个 Claude Code 会话期间保持
- 每次远程操作使用 `mcp__windows-cli__ssh_execute`，`connectionId` 固定为 `remote-host`
- 超过 5 分钟无操作时，执行 `echo ping` 保持活跃

### 断开连接

```json
{
  "connectionId": "remote-host"
}
```

使用 `mcp__windows-cli__ssh_disconnect` 断开。

## 工作流

### 激活流程

```
用户在终端中激活本 Skill
    ↓
检查是否已有连接 "remote-host"
    ├── 已存在 → 验证连通性
    └── 不存在 → 创建连接
        ├── create_ssh_connection(connectionId="remote-host", ...)
        └── ssh_execute("hostname && uptime") 验证
    ↓
报告连接状态给用户
    ↓
进入远程操作模式：后续对话默认通过 SSH 执行
```

### 每次对话规则

1. 本 Skill 激活后，**替换后续对话的默认操作模式**
2. 用户在对话中提出的任何涉及服务器的请求，默认通过此 SSH 连接执行
3. 保持连接活跃
4. 用户明确要求断开后，断开并恢复本地模式

## 错误处理

| 错误场景 | 处理方式 |
|---------|---------|
| 连接超时 | 重试 2 次，每次间隔 3 秒，仍失败则报告用户 |
| 密钥认证失败 | 报告用户检查 SSH 密钥配置 |
| 连接已断开 | 自动重新建立连接 |
| 命令执行失败 | 返回错误码和 stderr |

## 注意事项

- SSH 密钥必须已在本地配置（`~/.ssh/id_rsa` 或等效密钥）
- 到 `47.104.159.142:22` 的网络必须可达
- 不要执行没有用户确认的危险操作
- 如需断开连接，用户可在对话中直接要求

## 参考资料

- `references/ssh-config.md` — SSH 连接配置参考