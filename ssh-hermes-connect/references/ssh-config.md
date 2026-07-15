# SSH 连接配置参考

## 连接参数

| 参数 | 值 |
|:---|:---|
| 主机 | `47.104.159.142` |
| 端口 | `22` |
| 用户名 | `root` |
| 认证方式 | SSH 密钥 |
| 连接 ID (ssh-hermes-connect) | `hermes` |
| 连接 ID (ssh-connect) | `remote-host` |

## 密钥文件位置

SSH 客户端自动在以下默认路径查找密钥：
- `~/.ssh/id_rsa`
- `~/.ssh/id_ed25519`
- `~/.ssh/id_ecdsa`

如果这些文件不存在，需要用户确认密钥位置。

## 网络要求

- 目标：`47.104.159.142:22`
- 协议：TCP
- 必须从本地网络可达

## MCP 工具映射

| 操作 | MCP 工具 | 参数 (ssh-hermes-connect) | 参数 (ssh-connect) |
|:---|:---|:---|:---|
| 创建连接 | `mcp__windows-cli__create_ssh_connection` | `connectionId: "hermes"` | `connectionId: "remote-host"` |
| 执行命令 | `mcp__windows-cli__ssh_execute` | `connectionId: "hermes"` | `connectionId: "remote-host"` |
| 断开连接 | `mcp__windows-cli__ssh_disconnect` | `connectionId: "hermes"` | `connectionId: "remote-host"` |
| 读取连接 | `mcp__windows-cli__read_ssh_connections` | 无参数 | 无参数 |
| 更新连接 | `mcp__windows-cli__update_ssh_connection` | `connectionId: "hermes"` | `connectionId: "remote-host"` |
| 删除连接 | `mcp__windows-cli__delete_ssh_connection` | `connectionId: "hermes"` | `connectionId: "remote-host"` |