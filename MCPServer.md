
# MCP Server

DevStar 内置 MCP（Model Context Protocol）Server，为 AI 助手提供对平台（仓库、Issue、PR、Actions、Wiki 等）的标准化访问能力。

## 概述

DevStar MCP Server 基于 [MCP 协议](https://modelcontextprotocol.io) 实现，允许第三方 AI 助手（例如 Claude Code、Cursor、VS Code Copilot）通过统一接口与 DevStar 平台交互。

### 核心特性

- 内置集成：DevStar 平台自带 MCP Server，无需额外部署；
- 功能覆盖全面：支持仓库、Issue、PR、Actions、Wiki 等功能；
- 标准协议：基于 MCP 规范实现消息与方法路由；
- 安全认证：通过 Bearer Token 等方式进行鉴权；
- HTTP 传输：以 HTTP POST 的形式接受 MCP 请求。

## 快速开始

推荐使用 **DevStar VS Code 插件** 自动配置 MCP Server：

1. 在 VS Code 扩展市场搜索并安装 `DevStar` 插件；
2. 点击左侧 DevStar 图标，输入 DevStar 实例地址（如 `http://<YOUR_DEVSTAR_HOST>`）并使用个人访问令牌登录；
3. 插件会自动检测运行环境并为本地或容器内的 IDE 配置 MCP Server；
4. 配置完成后，AI 助手即可通过 MCP 访问 DevStar 平台功能。

### 手动配置（高级用户）

若不使用插件，可手动添加 MCP 配置，基本步骤如下：

1. 在 DevStar 平台生成 Personal Access Token（设置 → 应用 → 访问令牌）；
2. 将 token 配置到目标 AI 客户端的 MCP 配置文件中，示例格式：

```json
{
	"mcpServers": {
		"devstar": {
			"type": "http",
			"url": "https://<YOUR_DEVSTAR_HOST>/api/mcp",
			"headers": { "Authorization": "Bearer <YOUR_TOKEN>" }
		}
	}
}
```

不同 AI 客户端的配置文件路径示例：

- Claude Code（macOS/Linux）：`~/.claude/mcp_servers.json`
- Cursor（macOS/Linux）：`~/.cursor/mcp.json`
- WorkBuddy：连接器 -> 自定义连接器 -> 配置MCP 会保存到 `~/.workbuddy/mcp.json`（macOS/Linux）或`%USERPROFILE%\.workbuddy\mcp.json`（Windows）

添加自定义连接器

#### VS Code Copilot（示例）

Copilot 的 MCP 配置文件位置：

- macOS: `~/Library/Application Support/Code/User/mcp.json`
- Windows: `%APPDATA%/Code/User/mcp.json`

配置方法：

1. 使用快捷键 `Ctrl + Shift + P` (Windows/Linux) 或 `Cmd + Shift + P` (macOS)；
2. 输入命令 `workbench.mcp.openUserMcpJson` 并执行；
3. 在打开的 `mcp.json` 中添加：

```json
{
	"servers": {
		"devstar": {
			"type": "http",
			"url": "http://<YOUR_DEVSTAR_HOST>/api/mcp",
			"headers": {
				"Authorization": "Bearer <YOUR_TOKEN>"
			}
		}
	}
}
```

详细路径与格式请参考对应 AI 客户端的官方文档或使用 DevStar 插件自动配置。

> 注意：替换 `<YOUR_TOKEN>` 与 `<YOUR_DEVSTAR_HOST>` 为实际值，配置完成后通常需要重启客户端以生效。
