# Agent Spec

这份文档面向 **Agent 模板开发者**。

它回答的是另一类问题：如果你要在 DevStar 里接入一个新的 Agent 模板仓，最少需要提供什么文件，平台会怎样启动它，runtime 又需要按什么方式和平台交互。

如果你的目标是**添加模板、启动实例、配置规则**，请看 [AgentTeam.md](./AgentTeam.md)。

## 先分清平台和 Agent 各自负责什么

要理解这套机制，先不要把“模板开发”“事件接收”“任务分发”“运行时执行”混在一起。

当前边界是这样的：

### 平台负责

- 模板导入与实例创建
- 容器启动与环境变量注入
- Bot 账号、Token 和权限裁剪
- 事件接收
- 事件入队
- 规则匹配与任务分发
- AI 设置解析与下发
- 执行状态记录

### Agent 负责

- 提供模板仓内容
- 提供启动入口
- 向平台注册上线
- 主动拉取任务
- 执行业务逻辑
- 把结果回写到代码托管平台

一句话说，平台负责把任务准备好并送到 runtime 面前，Agent 负责把任务真正做掉。

## 核心对象

当前实现里，至少要区分下面几个对象：

1. `AgentRepo`
   表示模板源。

2. `Devcontainer`
   表示实际运行中的 Agent runtime 容器。

3. `AgentServiceRegistration`
   表示 runtime 在平台上的在线注册记录。

4. `Subscription`
   表示挂在 registration 上的一条规则；一条 registration 可以挂多条 subscriptions。

5. `AgentServiceEvent`
   表示平台内部的一条任务记录，等待或已经被某个 runtime 处理。

这些对象分别解决的是：

- 模板从哪里来
- 容器起了没有
- runtime 是否在线
- 哪些规则会命中某个事件
- 具体一条事件任务当前处理到哪一步

## 一个新模板仓最少要有什么

一个可被 Agent Team 使用的模板仓，当前最少需要提供：

- `.devstar/devcontainer.json`
- `.devstar/entrypoint.sh`

如果模板是常驻订阅式 Agent，通常还会有一个自己的 adapter 程序，例如：

- `pr_agent/servers/devstar_adapter.py`

一个最小目录结构大致如下：

```text
your-agent-repo/
├── .devstar/
│   ├── devcontainer.json
│   └── entrypoint.sh
└── your_agent/
    └── adapter.py
```

这里有一个需要说清楚的细节：**adapter 的路径不是平台约定死的**。

平台只负责执行 `.devstar/entrypoint.sh`。至于 adapter 放在仓库里的哪个路径、启动哪个 Python 文件，都是模板自己决定的。

也就是说：

- 平台不会自动扫描“哪个文件叫 adapter”
- 平台也不会根据仓库结构自动推断入口
- 真正决定启动哪个程序的是 `.devstar/entrypoint.sh`

如果问“**adapter 应该放在哪里**”，当前建议是：

- 放在模板仓自己的业务代码目录里
- 放在 `workspaceFolder` 下能直接访问到的位置
- 路径保持稳定，不要依赖运行时临时生成

常见写法可以是：

- `your_agent/adapter.py`
- `src/your_agent/adapter.py`
- `pr_agent/servers/devstar_adapter.py`

平台并不要求必须叫 `adapter.py`，也不要求必须放在某个固定目录。  
**推荐原则只有一条：这个路径应该对模板开发者自己来说足够自然，并且能在 `.devstar/entrypoint.sh` 里被明确写死。**

## 这几个文件分别干什么

### `.devstar/devcontainer.json`

这个文件描述容器如何构建和启动。

当前平台允许模板自己定义：

- 构建上下文
- Dockerfile
- build target
- 容器用户
- 工作目录

它的职责只是描述镜像，不负责声明平台权限，也不负责声明订阅规则。

一个最小可用的例子可以长成这样：

```json
{
  "name": "DevStar PR Agent",
  "build": {
    "dockerfile": "../docker/Dockerfile",
    "context": "..",
    "target": "devstar_adapter"
  },
  "overrideCommand": true,
  "remoteUser": "root",
  "containerUser": "root",
  "workspaceFolder": "/workspaces/pr-agent",
  "forwardPorts": []
}
```

通常最关键的字段是：

- `build.dockerfile`
- `build.context`
- `build.target`
- `workspaceFolder`

其中 `workspaceFolder` 最好和模板仓在容器内的实际工作目录保持一致，这样 `entrypoint.sh` 和 adapter 的相对路径会更直观。

### `.devstar/entrypoint.sh`

这是平台统一执行的启动入口。

平台不会在代码里写死“执行哪个 Python 文件”或“执行哪个二进制”，而是在容器 ready 后执行这个脚本。

一个常见的启动脚本通常做三件事：

1. 切换到模板工作目录
2. 启动常驻 adapter
3. 防止重复启动

例如：

```sh
#!/usr/bin/env sh
set -eu

agent_repo_path="${AGENT_REPO_PATH:-$(pwd)}"
adapter_script="your_agent/adapter.py"

cd "$agent_repo_path"

if pgrep -f "$adapter_script" >/dev/null 2>&1; then
  echo "adapter already running"
  exit 0
fi

nohup python "$adapter_script" >/tmp/agent_adapter.log 2>&1 &
echo "started adapter"
```

这里还要特别说明两点：

1. `adapter_script` 是**仓库内相对路径**，不是平台固定值。  
   如果你的 adapter 放在 `foo/bar/run.py`，这里就应该写 `foo/bar/run.py`。

2. 平台不会替你补这条路径。  
   只要 `entrypoint.sh` 能在容器里正确找到并启动 adapter，平台就不会关心它在仓库中的具体位置。

以当前 PR Agent 模板为例：

- 启动脚本在 `.devstar/entrypoint.sh`
- 实际 adapter 路径是 `pr_agent/servers/devstar_adapter.py`

如果你要做一个新的 Python 模板，最省事的做法通常是直接采用类似结构：

```text
your-agent-repo/
├── .devstar/
│   ├── devcontainer.json
│   └── entrypoint.sh
└── your_agent/
    └── adapter.py
```

然后在 `.devstar/entrypoint.sh` 里明确写：

```sh
adapter_script="your_agent/adapter.py"
```

## 平台会给 runtime 注入什么

平台在启动和执行事件时，会把运行信息注入给 runtime。

### 启动时最关键的环境变量

当前建议直接依赖这些已有变量：

- `SELF_URL`
- `SELF_ADDRESS`
- `DEVSTAR_TOKEN`

对 subscription runtime 来说，通常还会用到：

- `DEVSTAR_AGENT_SCOPE_KIND`
- `DEVSTAR_AGENT_SCOPE_OWNER_ID`
- `DEVSTAR_AGENT_SCOPE_REPO_ID`

模板仓相关信息还包括：

- `AGENT_REPO_PATH`
- `AGENT_REPO_NAME`
- `AGENT_REPO_OWNER`

如果模板声明需要项目仓，还可能拿到：

- `WORK_REPO_PATH`
- `WORK_REPO_LINK`
- `WORK_REPO_ID`
- `WORK_REPO_OWNER`
- `WORK_REPO_NAME`

## 推荐的运行方式

当前推荐的常驻订阅式 Agent 运行方式，不是对外暴露一个 webhook server，而是：

1. runtime 启动后读取平台环境变量
2. 向平台注册上线
3. 周期性 heartbeat
4. 主动轮询下一条任务
5. 执行业务逻辑
6. 成功则 ack，失败则 fail

这套模型的关键点在于：**平台先收事件，runtime 再主动拉任务。**

如果换成更工程化的说法，就是把三层职责拆开：

1. `devcontainer.json`
   负责把容器构出来。

2. `entrypoint.sh`
   负责在容器里把 adapter 启起来。

3. `adapter.py`
   负责向平台注册、保活、拉任务、处理任务、回报结果。

## 控制面接口

当前 runtime 和平台交互的核心接口有 5 个：

1. `POST /-/agent-services/instances/register`
2. `POST /-/agent-services/instances/heartbeat`
3. `GET /-/agent-services/instances/next-event`
4. `POST /-/agent-services/events/{event_id}/ack`
5. `POST /-/agent-services/events/{event_id}/fail`

此外，平台内部还提供统一发布入口：

- `POST /-/agent-services/publish`

这个入口主要给平台自己的 notifier、chatbot 和其他内置工作流使用，不是模板 runtime 日常直接调用的主入口。

## 注册阶段

runtime 启动后，首先应调用：

`POST /-/agent-services/instances/register`

一个最小 payload 形态通常类似：

```json
{
  "version": "devstar-agent-runtime-v1",
  "scope": {
    "kind": "repository"
  }
}
```

这里的 `register` 更像：

- Agent 上线确认
- 回传自己理解到的默认运行信息

而不是让 runtime 在这个阶段自由改写平台已经固化好的规则。

## 运行阶段

### heartbeat

runtime 周期性调用：

`POST /-/agent-services/instances/heartbeat`

平台据此维护在线状态和最后心跳时间。

### next-event

runtime 轮询：

`GET /-/agent-services/instances/next-event`

没有任务时返回 `204 No Content`；有任务时返回平台定义的一份事件 envelope。

## 事件是怎么进入这条链路的

当前已经不是“仓库 webhook 直接打到 Agent 容器”。

现在更准确的流程是：

1. 事件先进入 DevStar 平台，来源可以是：
   - 仓库业务事件 notifier
   - 兼容路径上的 repo webhook
   - 平台内部 `publish` 调用
2. 平台把它转成内部 `AgentServiceEvent`
3. 平台按 subscriptions 做匹配
4. 命中的 runtime 再通过 `next-event` 主动拉取任务

也就是说，runtime 拿到的不是原始 webhook HTTP 请求，而是平台标准化之后的一条内部任务。

## 匹配和投递规则

每条 subscription 当前至少有三组关键维度：

- `scope`
- `subscribed_events`
- `delivery_mode`

### 当前支持的 scope

- `repository`
- `owner`
- `global`

### 当前支持的 delivery mode

- `single_best`
- `broadcast`

默认模式是 `single_best`，优先级为：

`repository > owner > global`

也就是说，如果同一个仓库被多条规则同时覆盖，平台默认只会把事件投给最具体的一层，避免出现重复处理。

## runtime 实际会收到什么

runtime 从 `next-event` 拿到的是一份平台统一包装后的 envelope。

顶层字段通常包括：

- `event_id`
- `delivery_id`
- `event`
- `action`
- `body`
- `repository`
- `credentials`
- `llm`
- `config`

其中：

- `body` 是业务事件 payload
- `repository` 提供仓库标识、App URL、API base URL、clone URL
- `credentials.service_account` 提供本次事件有效的 Bot 身份和 token
- `llm` 提供当前目标仓库解析出来的 AI 设置
- `config.managed_secrets` 提供平台准备的托管密钥

对 DevStar 自己的 PR / 评论事件来说，`body` 本质上仍然对应平台内部构造出来的业务 payload，例如 PR 事件或 PR 评论事件的 JSON 结构；只是它现在不再通过直接 webhook 推送方式送达，而是被平台包进统一 envelope 后，由 runtime 主动拉取。

## adapter 一般需要做什么

一个常驻 adapter 程序，通常至少需要完成下面这些事：

1. 读取 `SELF_URL` 和 `DEVSTAR_TOKEN`
2. 读取 `DEVSTAR_AGENT_SCOPE_*`
3. 注册上线
4. heartbeat
5. 轮询 `next-event`
6. 把 envelope 中的 `body` 转成上游 Agent 自己理解的输入
7. 执行上游 Agent
8. 用 `ack` 或 `fail` 回报结果

## Python adapter 的推荐拆分

如果你用 Python 写 adapter，建议至少拆成下面这些函数：

1. `_platform_url()`
2. `_instance_token()`
3. `_runtime_scope_from_env()`
4. `_registration_payload()`
5. `_configure_settings_for_event(event_payload)`
6. `_process_event(event_payload)`
7. `_register(session)`
8. `_heartbeat(session)`
9. `_next_event(session)`
10. `_ack(session, event_id, summary)`
11. `_fail(session, event_id, error)`
12. `run_forever()`

这样平台交互层和业务处理层会更自然地分开。

## PR Agent 参考实现

当前最直接的参考实现就是 PR Agent 模板仓：

- `https://devstar.cn/devstar-agents/pr-agent`

你可以重点参考两部分：

1. `.devstar/entrypoint.sh`
   负责启动常驻 adapter

2. `pr_agent/servers/devstar_adapter.py`
   负责 `register / heartbeat / next-event / ack / fail`，以及把平台事件映射成 PR Agent 自己的处理入口

如果你照着 PR Agent 做一个自己的模板，最需要抄的不是“代码长得像不像”，而是下面这条最小闭环：

1. `.devstar/devcontainer.json` 能把镜像正确构出来
2. `.devstar/entrypoint.sh` 能在容器里正确启动你的 adapter
3. adapter 能完成 `register -> heartbeat -> next-event -> ack/fail`

## 做一个新 Agent 模板仓的最小步骤

如果你要从零做一个新的 Agent 仓库，当前最小步骤可以按下面走：

1. 准备 `.devstar/devcontainer.json`
2. 准备 `.devstar/entrypoint.sh`
3. 写一个常驻 adapter
4. 在 adapter 中实现 `register / heartbeat / next-event / ack / fail`
5. 让 adapter 能读取平台返回的 `repository / credentials / llm / config`
6. 把 `body` 转成你自己的业务处理逻辑
7. 在 DevStar 中通过 Agent Team 添加这个模板并启动

这里再补一条经常会被问到的细节：

8. **把 adapter 放到模板仓自己的业务目录里，并在 `.devstar/entrypoint.sh` 中显式引用它**

也就是说，这一步不是“平台帮你决定 adapter 放哪”，而是：

- 你先决定仓库里哪一层最适合放 runtime 入口
- 再由 `entrypoint.sh` 明确启动那个文件

对于一个全新模板，最简单的默认选择就是：

- 代码放在 `your_agent/adapter.py`
- 启动脚本里写 `adapter_script="your_agent/adapter.py"`

## 一个最小可运行示例

如果你第一次做这类模板，可以先按 PR Agent 的形态理解最小可运行版本：

1. 仓库里有 `.devstar/devcontainer.json`
2. 仓库里有 `.devstar/entrypoint.sh`
3. `entrypoint.sh` 启动 `pr_agent/servers/devstar_adapter.py`
4. adapter 读取 `SELF_URL` 和 `DEVSTAR_TOKEN`
5. adapter 调 `register`
6. adapter 定时 `heartbeat`
7. adapter 轮询 `next-event`
8. adapter 把 `body` 映射成 PR Agent 自己的处理调用
9. 处理完成后 `ack` 或 `fail`

只要这条闭环走通，模板就已经具备“能被 Agent Team 启动并持续工作的基本能力”。

## 当前限制

- 当前主路径以 Docker 验证为主。
- K8s 适配不在这份文档的重点范围内。
- 这份文档描述的是当前推荐约定，不是长期冻结不变的外部标准。

## 一句话总结

如果你是模板开发者，可以把当前规范理解成：

> 你提供模板仓、启动脚本和 adapter；平台负责收事件、配权限、发 token、做匹配，你的 runtime 负责注册上线、主动拉任务并执行业务逻辑。
