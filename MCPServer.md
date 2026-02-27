# MCP Server

DevStar 内置了 MCP (Model Context Protocol) Server，为 AI 编程助手提供对 DevStar 平台的完整访问能力，包括代码仓库、Issues、Pull Requests、Actions 等所有核心功能。

## 概述

DevStar MCP Server 是一个基于 [MCP 协议](https://modelcontextprotocol.io) 的服务端实现，允许 AI 编程助手（如 Claude Code、Cursor、VS Code Copilot）通过标准化的方式访问 DevStar 平台的各项功能。

### 核心特性

- **内置集成**：无需额外部署，DevStar 平台直接提供 MCP Server
- **完整功能覆盖**：支持仓库、Issue、PR、Actions、Wiki 等所有核心功能
- **标准协议**：基于 MCP 2024-11-05 协议规范
- **安全认证**：支持 Bearer Token 认证
- **HTTP 传输**：通过标准 HTTP POST 请求进行通信

## 架构设计

```
┌─────────────────────────────────────────────────────────┐
│                    MCP 客户端                           │
│     (Claude Code / Cursor / VS Code Copilot)           │
└─────────────────────┬───────────────────────────────────┘
                      │ HTTP POST /api/mcp
                      │ Authorization: Bearer <token>
                      ▼
┌─────────────────────────────────────────────────────────┐
│              DevStar MCP Server                         │
│  • JSON-RPC 消息处理                                     │
│  • 方法路由: initialize/tools/list/tools/call            │
│  • 工具执行调度                                          │
└─────────────────────┬───────────────────────────────────┘
                      ▼
┌─────────────────────────────────────────────────────────┐
│          工具实现层 (10 大类，共 89 个工具)              │
│  ┌──────────┬──────────┬─────────┬─────────┬────────┐  │
│  │ actions  │   repo   │  issue  │   pull  │  label │  │
│  │  (27个)  │  (16个)  │  (11个) │  (4个)  │  (9个) │  │
│  └──────────┴──────────┴─────────┴─────────┴────────┘  │
│  ┌──────────┬──────────┬─────────┬─────────┬────────┐  │
│  │ milestone│  wiki    │ release │user/    │   org  │  │
│  │  (5个)   │  (6个)   │  (5个)  │search   │ actions │  │
│  │          │          │         │  (5个)  │ (12个) │  │
│  └──────────┴──────────┴─────────┴─────────┴────────┘  │
└─────────────────────────────────────────────────────────┘
```

## 快速开始

DevStar MCP Server 提供开箱即用的体验，通过 DevStar VS Code 插件自动配置，无需手动配置。

### 使用 DevStar VS Code 插件（推荐）

**这是最简单的方式，完全自动化配置。**

1. **安装 DevStar VS Code 插件**
   - 在 VS Code 扩展市场搜索 "DevStar"
   - 点击安装

2. **登录 DevStar 账号**
   - 点击 VS Code 左侧的 DevStar 图标
   - 输入 DevStar 平台地址（如 `https://devstar.cn`）
   - 输入用户名和访问令牌

3. **自动配置 MCP Server**
   - 登录后，插件会自动检测运行环境并配置 MCP Server
   - 容器环境：配置到容器内的 MCP 配置文件（路径因环境而异）
   - 本地环境：配置到本地 MCP 配置文件（路径因 IDE 而异）
   - 配置内容自动包含正确的认证令牌和 API 地址

4. **开始使用**
   - 在 AI 助手中直接对话
   - AI 助手可以访问 DevStar 平台的所有功能

### 手动配置（高级用户）

如果你需要手动配置（不使用 DevStar VS Code 插件），请按照以下步骤：

#### 1. 获取访问令牌

在 DevStar 平台创建 Personal Access Token：

1. 登录 DevStar 平台
2. 进入 **设置** → **应用** → **访问令牌**
3. 点击 **生成新令牌**
4. 设置令牌名称
5. 选择权限范围（建议至少包含 `read:user`、`read:repository`、`write:issue` 等）
6. 复制生成的令牌（注意：令牌只显示一次）

#### 2. 根据你的 AI 编程环境配置

**Claude Code**

配置文件位置：
- macOS/Linux: `~/.claude/mcp_servers.json`
- Windows: `%APPDATA%\Claude\mcp_servers.json`

```json
{
  "mcpServers": {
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

**Cursor**

配置文件位置：
- macOS/Linux: `~/.cursor/mcp.json`
- Windows: `%USERPROFILE%\.cursor\mcp.json`

<!-- TODO: 添加 Cursor 的详细配置说明 -->

```json
{
  "mcpServers": {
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

**Windsurf**

<!-- TODO: 添加 Windsurf 的配置说明 -->

**VS Code Copilot**

VS Code Copilot 的 MCP 配置文件位置：
- **macOS**: `~/Library/Application Support/Code/User/mcp.json`
- **Windows**: `%APPDATA%/Code/User/mcp.json`

配置方式：
1. 使用快捷键 `Ctrl + Shift + P` (Windows/Linux) 或 `Cmd + Shift + P` (macOS)
2. 输入命令 `workbench.mcp.openUserMcpJson` 并执行
3. 在打开的 `mcp.json` 配置文件中添加以下内容：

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

**Trae IDE（容器环境）**

Trae IDE 运行在容器内部，其 MCP 配置文件位于：
- **容器内路径**: `/root/.trae-server/data/Machine/mcp.json`

由于 Trae IDE 运行在容器内，需要通过 SSH 访问容器来修改配置文件。建议使用 **DevStar VS Code 插件**自动配置，插件会自动处理容器内的配置。

如果需要手动配置，SSH 进入容器后，编辑配置文件：

```bash
# SSH 进入容器
ssh root@<container-ip>

# 编辑 MCP 配置文件
vi /root/.trae-server/data/Machine/mcp.json
```

添加以下内容：

```json
{
	"mcpServers": {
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

> **注意**：
> - 将 `<YOUR_TOKEN>` 替换为你的访问令牌
> - 将 `https://devstar.cn` 替换为你的 DevStar 实例地址
> - Windows 和 Linux 平台的具体配置路径可能因 IDE 版本而异，请参考对应 IDE 的官方文档
> - 配置完成后需要重启 IDE 以使更改生效