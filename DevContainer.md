# DevContainer 容器化开发环境

## AI CLI based on DevContainer

AI CLI 用于在 DevContainer 终端中直接使用常见 AI 编程工具。DevStar 可以通过启动脚本在创建开发容器时自动安装对应 CLI，并复用平台 AI 设置中的模型密钥、Base URL 和模型配置，减少进入容器后的手动安装和配置步骤。

### 添加启动脚本

1. 打开需要使用 AI CLI 的仓库，点击 **设置 → 开发容器 → 脚本管理**。
2. 在 **启动脚本** 区域点击 **+ New Script**。
3. 输入下面的脚本名，并按 **Enter** 保存：

```text
DEVSTAR_INSTALL_CLAUDE_CODE
```

`DEVSTAR_INSTALL_CLAUDE_CODE` 表示：创建 DevContainer 时自动安装 Claude Code CLI。

* 容器密钥环境配置与 AI Setting 复用

如果在 DevStar 的 **AI 设置 → API 设置** 中配置了 `API Key`、`Base URL` 和 `Model`，创建 DevContainer 时会和启动脚本一并自动注入到容器环境变量中：

```text
LLM_API_KEY
LLM_BASE_URL
LLM_MODEL
```

AI CLI 启动脚本会优先使用自己的设置密钥/变量，在**变量管理 → 密钥/变量**中设置，例如 Claude Code 的 `ANTHROPIC_API_KEY`、`ANTHROPIC_BASE_URL`、`ANTHROPIC_MODEL`；如果没有配置工具专属变量，则自动复用上面的 `LLM_*` 配置。

### 创建开发容器

1. 回到仓库页面，点击顶部的 **开发容器**。
2. 在右侧 **容器管理** 操作区点击 **创建开发容器**。
3. 等待 DevContainer 创建完成。

创建过程中，DevStar 会执行刚才添加的启动脚本并使用变量/密钥，完成安装配置 Claude Code。

如果之前已经创建过 DevContainer，需要删除后重新创建，新添加的启动脚本才会执行。

### 在项目目录下执行 Claude

1. DevContainer 创建完成后，在 **开发容器** 页面点击 **使用 WebTerminal 打开**，或用 VS Code / Cursor 等方式打开项目，即进入了DevContainer开发容器中的项目目录：

例如仓库名是 `vitepress`：

```bash
root@df508de70a88:/workspaces/vitepress# 
```

2. 先检查 Claude Code 是否安装成功：

```bash
claude --version
```

3. 执行 Claude Code：

```bash
claude
```

如果还需要其他 AI CLI，可以继续点击 **+ New Script**，再输入对应脚本名：

| AI CLI | 启动脚本名 | 容器内执行命令 |
|--------|--------|--------|
| Claude Code | `DEVSTAR_INSTALL_CLAUDE_CODE` | `claude` |
| Gemini CLI | `DEVSTAR_INSTALL_GEMINI` | `gemini` |
| iFlow CLI | `DEVSTAR_INSTALL_IFLOW_CLI` | `iflow` |
| OpenCode | `DEVSTAR_INSTALL_OPENCODE` | `opencode` |
| Qwen CLI | `DEVSTAR_INSTALL_QWEN_CLI` | `qwen` |
| Codex CLI | `DEVSTAR_INSTALL_CODEX_CLI` | `codex` |

> 添加脚本可以自定义任意Bash脚本

* 脚本标签和优先级说明

脚本列表中的标签表示脚本来源：

| 标签 | 含义 |
|--------|--------|
| `User` | 当前用户配置的脚本 |
| `Repo` | 当前仓库配置的脚本 |
| `Org` | 当前组织配置的脚本 |
| `Global` | 管理后台配置的全局脚本 |
| `devstar.cn` | DevStar 平台提供的默认脚本 |

同名脚本按以下优先级生效：

```text
User > Repo > Org > Global > devstar.cn
```

在设置中AI设置 > API设置里配置LLM_API_KEY、LLM_BASE_URL和LLM_MODEL为DeepSeek API和OpenAI API的测试结果：

| CLI 工具 | 环境变量 / 配置方式 | deepseek-chat 兼容性 | gpt-5.5 兼容性 |
|---|---|---|---|
| Claude Code | `ANTHROPIC_API_KEY` / `ANTHROPIC_BASE_URL` / `ANTHROPIC_MODEL` | ✅ 正常识别配置，但不支持该 API / 模型协议 | ✅ 正常识别配置，但 OpenAI `gpt-5.5` 不是 Claude Code 适配模型 |
| Gemini CLI | `GEMINI_API_KEY` / `GOOGLE_API_KEY` / `GEMINI_MODEL` / `GEMINI_CLI_TRUST_WORKSPACE` | ✅ 正常识别配置，但 Gemini CLI 走 Google API，不支持 DeepSeek API | ✅ 正常识别配置，但 Gemini CLI 走 Google API，不支持 OpenAI API |
| OpenCode | `OPENAI_API_KEY` / `OPENAI_BASE_URL` / `OPENAI_MODEL` + `opencode.json` + `auth.json` | ✅ 可以正常使用 `deepseek-chat` | ✅ 可以正常使用 `gpt-5.5` |
| Qwen CLI | `QWEN_API_KEY` / `QWEN_BASE_URL` / `QWEN_MODEL` + OpenAI-compatible 配置 | ✅ 可以正常使用 `deepseek-chat` | ✅ 可以正常使用 `gpt-5.5` |
| Codex CLI | `OPENAI_API_KEY` / `OPENAI_BASE_URL` / `OPENAI_MODEL` + `~/.codex/config.toml`  | ✅ 正常识别配置，但 DeepSeek 不支持 Codex 使用的 `/responses` API | ✅ 可以正常使用 `gpt-5.5` |
| iFlow CLI | `IFLOW_API_KEY` / `IFLOW_BASE_URL` / `IFLOW_MODEL_NAME` + `~/.iflow/settings.json` | ✅ 可以正常使用 `deepseek-chat` | ✅ 可以正常使用 `gpt-5.5` |
