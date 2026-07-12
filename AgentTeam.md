# Agent Team

Agent Team 用来管理 DevStar 平台中的 Agent 模板、作用范围规则，以及运行中的 Agent runtime。

如果按读者角色区分：

- 想知道**怎么添加模板、怎么启动、怎么配置规则**，看这份文档。
- 想知道**怎么从模板创建并开发一个新的 Agent**，看 [CreateAgentTemplate.md](./CreateAgentTemplate.md)。

## 这套机制现在是怎么工作的

当前这类常驻订阅式 Agent，不再采用“仓库事件直接回调到 Agent 容器”的模式，而是采用平台托管的事件分发方式：

1. 仓库事件先进入 DevStar 平台。
2. 平台把事件转换成内部任务，并按规则做匹配。
3. 运行中的 Agent runtime 主动向平台拉取任务。
4. Agent 处理完成后，再把结果回写到仓库。

这意味着两件事：

- 平台负责公共部分，例如事件接入、权限裁剪、Bot token 发放、AI 设置解析和任务分发。
- Agent 负责业务部分，例如如何理解事件、如何调用模型、如何生成评论或执行结果。

为了避免同一个仓库同时命中多条规则后重复处理，默认投递模式是 `single_best`，优先级为：

`repository > owner > global`

只有显式配置成 `broadcast` 的规则，才会一起收到同一事件。

## 从哪里启动 Agent

同一个模板可以从不同页面启动，不同页面对应不同的作用范围：

1. **仓库页**
   新增或更新一条仓库级规则，只处理当前仓库的事件。

2. **组织页 / 用户页**
   新增或更新一条 owner 级规则，处理该组织或用户名下仓库的事件。

3. **管理后台**
   新增或更新一条全局规则，处理整个平台范围内的匹配事件。

入口分别是：

- 仓库页：`目标仓库 -> Settings -> AI -> Agent`
- 组织页：`组织 -> Settings -> AI -> Agent`
- 用户页：`User Settings -> AI -> Agent`
- 管理后台：`Admin -> AI -> Agent`

## 推荐示例

当前推荐用 PR Agent 作为最容易理解的示例模板。

模板仓地址：

- `https://devstar.cn/devstar-agents/pr-agent`

这个模板的运行方式是：

- 平台启动 runtime
- runtime 启动 adapter
- adapter 向平台注册
- adapter 轮询任务
- adapter 把事件转成 PR Agent 自己的处理调用

如果只是想先把主链路跑通，最稳的做法是直接先用这个模板仓，不要一开始就自己造一个全新模板。

## 第一步：添加模板

在 `Add Agent` 中，配置的是**模板本身**，不是某一条具体规则。

当前需要填写的字段包括：

1. `Repository URL`
   模板仓地址。

2. `Branch`
   模板分支。

3. `Template Repo Username`
   访问私有模板仓时使用的用户名。

4. `Template Repo Secret`
   访问私有模板仓时使用的令牌或密码。

5. `Default Event Preset` 或 `Custom Event Set`
   模板默认支持的事件集合。

6. `Name`
   可选，模板显示名。

7. `Description`
   可选，模板说明。

这些信息决定的是：

- 模板从哪里拉取
- 模板默认支持哪些事件
- 后续启动规则时默认展示哪一组事件

## 第二步：启动或编辑规则

在 `Launch` / `Edit Rule` 中，配置的是**某一条具体规则**。

当前可以配置的内容包括：

1. **Subscribed events**
   这条规则实际订阅哪些事件。

2. **Bot access profile**
   这条规则按什么权限档位运行。

3. **Delivery mode**
   这条规则采用 `single_best` 还是 `broadcast`。

这里有一个容易误解的点：

`Edit Rule` 中显示的事件列表，不是整个平台的完整事件目录，而是**该模板当前声明支持的事件子集**。

例如 PR Agent 模板如果当前仍然使用 `PR review preset`，那么规则编辑里只会看到 PR 相关事件。这不是平台缺功能，而是模板本身的约束。

## 启动后的平台行为

点击 `Launch` 之后，平台会完成以下事情：

- 创建或复用一个 runtime
- 固化这条规则的注册意图
- 准备 Bot 账号和 token
- 在后续事件真正命中目标仓库时，按目标仓库再次做权限裁剪

这也是为什么 owner 级和 global 级规则不需要在启动时逐仓绑定：真正的仓库权限是在事件命中时按目标仓库动态计算的。

## 权限语义

当前有一条非常重要的规则：

**启动 Agent 的用户权限，是 Agent 权限的上限。**

这意味着：

- Launch 时申请的 Bot 权限，不能超过启动用户自己已有的仓库权限。
- owner / global 规则命中某个具体仓库时，也会再次按该仓库上的启动用户权限做裁剪。
- 如果启动用户后来失去该仓库访问权限，平台会拒绝继续把相关事件交给该实例处理。

## 触发方式

以 PR Agent 为例，启动完成后，最常见的触发方式是在 Pull Request 下发表评论。

常见命令包括：

- `/review`
- `/improve`
- `/describe --pr_description.publish_description_as_comment=true`

评论发出后，事件会先进入 DevStar 平台，再由匹配规则的 runtime 异步消费并回复。

执行时，平台会按**目标仓库**解析 AI 设置，并把对应的 `base_url`、`api_key`、`model` 下发给 Agent adapter。

## 模板仓需要提供什么

一个可被 Agent Team 使用的模板仓，至少需要提供：

- `.devstar/devcontainer.json`
- `.devstar/entrypoint.sh`

如果是常驻订阅式 Agent，通常还需要自己的 adapter 程序，例如：

- 一个常驻进程
- 读取平台事件 payload 的逻辑
- 把平台事件转换成上游 Agent 可理解输入的逻辑

这里也补一句容易卡住的细节：  
**adapter 的路径不是平台固定的。** 模板仓里真正启动哪个程序，是由 `.devstar/entrypoint.sh` 决定的。  
以 PR Agent 为例，它当前启动的是仓库里的 `pr_agent/devstar/adapter.py`，错误日志cat /tmp/devstar_adapter.log

这些内容在 [AgentSpec.md](./AgentSpec.md) 里有更完整的说明。

## 当前限制

- 当前主路径以 Docker 验证为主。
- K8s 相关适配不在这份文档的重点范围内。
- 如果模板来自上级 DevStar 实例，需要正确配置 `PARENT_DOMAIN`、`PARENT_AGENT_ORG` 和 `PARENT_ACCESS_TOKEN`。
