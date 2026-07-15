# SSH Connect Skills

一组用于 Claude Code 的 SSH 远程连接 Skills，帮助快速建立与远程主机的持久 SSH 连接。

## 包含的 Skills

### 1. `ssh-hermes-connect` — SSH + Hermes 连接器

激活后，当前 Claude Code 对话将始终通过 SSH 连接到远程主机，并自动探查与通信 **Hermes** 服务。

**连接 ID**: `hermes`

**适用场景**：
- 需要与远程主机上的 Hermes 服务交互
- 需要 SSH 远程访问 + 自动识别远程服务

### 2. `ssh-connect` — SSH 纯连接器

激活后，当前 Claude Code 对话将始终通过 SSH 连接到远程主机。不涉及 Hermes 交互，仅管理 SSH 连接。

**连接 ID**: `remote-host`

**适用场景**：
- 只需远程 shell 访问
- 不需要与特定远程服务交互

## 安装

### 方式一：手动安装

将 `ssh-hermes-connect/` 和 `ssh-connect/` 目录复制到 Claude Code 的 skills 目录：

```bash
# 克隆本仓库
git clone git@github.com:Swcmb/ssh-connect-skills.git

# 将 Skills 复制到 Claude Code 的 skills 目录
cp -r ssh-connect-skills/ssh-hermes-connect ~/.claude/skills/
cp -r ssh-connect-skills/ssh-connect ~/.claude/skills/
```

### 方式二：使用 .skill 包

如果 Claude Code 支持 `.skill` 包格式，将对应目录打包后导入即可。

## 使用

### 前置条件

1. **SSH 密钥**：确保本地已配置 SSH 密钥（`~/.ssh/id_rsa` 或 `~/.ssh/id_ed25519`）
2. **网络可达**：确保本机可访问 `47.104.159.142:22`
3. **MCP 工具**：需要 `windows-cli` MCP 服务器提供 SSH 工具

### 基本用法

#### 使用 `ssh-hermes-connect`

在 Claude Code 中键入：

```
/ssh-hermes-connect
```

Skill 激活后自动：
1. 建立 SSH 连接到 `47.104.159.142`（root 用户，密钥认证）
2. 验证连接连通性
3. 探查远程主机上的 Hermes 服务状态
4. 后续对话中所有远程操作默认通过此 SSH 连接执行

#### 使用 `ssh-connect`

在 Claude Code 中键入：

```
/ssh-connect
```

Skill 激活后自动：
1. 建立 SSH 连接到 `47.104.159.142`（root 用户，密钥认证）
2. 验证连接连通性
3. 后续对话中所有远程操作默认通过此 SSH 连接执行

### 断开连接

在对话中告知 Claude 断开连接即可，例如：

> "断开 SSH 连接"

## 连接参数

| 参数 | 值 |
|:---|:---|
| 主机 | `47.104.159.142` |
| 端口 | `22` |
| 用户名 | `root` |
| 认证方式 | SSH 密钥 |

## 依赖

- **Claude Code** — 命令行 AI 编程助手
- **windows-cli MCP 服务器** — 提供 SSH 连接管理工具：
  - `mcp__windows-cli__create_ssh_connection`
  - `mcp__windows-cli__ssh_execute`
  - `mcp__windows-cli__ssh_disconnect`
  - `mcp__windows-cli__read_ssh_connections`

## 许可

[MIT](LICENSE)

## 相关项目

- [sshm-hermes](https://github.com/Swcmb/sshm-hermes) — 原始 SSH Hermes 连接器 Skill