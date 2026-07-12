# 创建一个新 Agent

这份文档介绍如何从模板创建并编排一个你自己的 Agent。

## 从模板创建

在 DevStar 上创建新仓库时，选择 **从模板创建**，模板选择 [templates/agent-template](https://www.devstar.cn/templates/agent-template)，填写你的仓库名称即可。

创建后你的仓库已经包含一个完整的 Agent 骨架，SDK 源码也已内嵌其中，不需要任何额外安装。

## 你可以改什么

### 必须改的

**`devstar/adapter.mjs`** — 这是你的 Agent 核心。找到 `handleEvent` 函数，把 TODO 替换为你的 Agent 逻辑：

```js
async function handleEvent(eventPayload, env) {
  const command = extractCommand(eventPayload);

  // 替换为你的逻辑
  const result = await myAgentRun(command);

  // 如果来源是评论，回复它
  const sourceEvent = extractSourceEvent(eventPayload);
  if (sourceEvent === "issue_comment" || sourceEvent === "pull_request_comment") {
    await replyToSourceComment(eventPayload, result);
  }

  return {summary: result};
}
```

**`.devstar/agent.json`** — 改成你的 Agent 信息：

```json
{
  "id": "my_agent",
  "display_name": "My Agent",
  "description": "一句话描述你的 Agent 做什么"
}
```

### 可以改的

**`.devstar/devcontainer.json`** — 如果你的 Agent 需要特定运行环境（如 Python、特定工具），修改这里指定自定义 Dockerfile。

**`.devstar/entrypoint.sh`** — 如果你的启动命令不是 `node devstar/adapter.mjs`，修改这里。一般不需要改。

**运行模式** — 默认是常驻模式（`subscription_service`）。如果你的 Agent 是 CLI 工具型（执行完就退出），改为 Runner 模式：
- `agent.json` 中设 `"launch_kind": "job_runner"`
- `adapter.mjs` 中把 `runDevstarAgent` 改为 `runDevstarAgentOnce`

**Python 适配器** — 如果你的 Agent 是 Python 项目，把 `adapter.mjs` 换成 `adapter.py`，SDK 的 Python 版本在 `devstar/agent-runtime/devstar_agent_runtime/` 目录下。`entrypoint.sh` 中把 `node` 改为 `python`。

### 不应该改的

**`devstar/agent-runtime/`** — 这是 SDK 源码，负责注册、心跳、事件轮询、结果回报等平台协议。不要修改这里的文件。SDK 更新时从 [templates/agent-template](https://www.devstar.cn/templates/agent-template) 同步。

## 如何适配你的 Agent

你的 Agent 可以是任何可执行程序——CLI 工具、Python 脚本、HTTP 服务等。适配器的职责是：

1. 从事件中提取用户命令（`extractCommand`）
2. 调用你的 Agent 执行命令
3. 如果来源是评论，回复结果（`replyToSourceComment`）
4. 返回摘要

```js
// 你的 Agent 可以是任何东西
async function myAgentRun(command) {
  // 方式一：调用 CLI
  const {exec} = await import("node:child_process");
  const result = execSync(`my-tool "${command}"`).toString();
  return result;

  // 方式二：调用 API
  // const resp = await fetch("http://my-agent:8080/run", {body: command});
  // return await resp.text();

  // 方式三：直接用 LLM
  // const resp = await fetch("https://api.deepseek.com/v1/chat/completions", ...);
  // return resp.choices[0].message.content;
}
```

## 案例参考

devstar-agents 组织下有四个已上线的 Agent 案例：

| 仓库 | 语言 | 模式 | 说明 |
|------|------|------|------|
| [pr-agent](https://www.devstar.cn/devstar-agents/pr-agent) | Python | 常驻 | PR 自动 review |
| [openclaw](https://www.devstar.cn/devstar-agents/openclaw) | JS | 常驻 | 任务型，支持飞书/微信 |
| [hermes](https://www.devstar.cn/devstar-agents/hermes) | JS | 常驻 | 任务型，支持飞书/微信 |
| [codex](https://www.devstar.cn/devstar-agents/codex) | JS | Runner | CLI 工具型，单次执行 |

建议从 [codex](https://www.devstar.cn/devstar-agents/codex) 开始参考——它最简单，适配器只有约 200 行。

## 上线

1. 将你的修改推送到仓库。
2. 在 DevStar 的 Agent Team 设置中添加你的仓库 URL。
3. 配置作用域和事件订阅，启动实例。
4. 在 Issue/PR 中 @mention 你的 Agent 验证。

详细的平台操作参见 [AgentTeam.md](./AgentTeam.md)。
