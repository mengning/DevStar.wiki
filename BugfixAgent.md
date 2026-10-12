# Bugfix Agent

Bugfix Agent 用来把一个明确的 Bug Report 修复成 Pull Request。用户只需要提供：

- 有源码和测试的项目仓库；
- 一个可复现的 Bug Issue；
- 期望的修复结果和测试命令。

最终可以得到：诊断说明、代码 diff、回归测试结果和 Pull Request。

## 五步看到效果

### 1. 创建演示项目

在 DevStar 中选择 **从模板创建仓库**，选择 `base` 模板创建一个新项目base作为演示项目，模板已提供项目的开发容器相关配置。

> 如果新建一个空白项目bugfix-demo，则需要根据DevStar项目规范配置开发容器.

为了让结果稳定可复现，先在演示项目中准备一个最小缺陷。在项目仓库根目录下加入一个故意存在缺陷的 Python 函数和测试。

> 如果直接使用你已有的、带测试的项目，跳过这一步。

`demo/username.py`：

```python
def display_name(value: str) -> str:
    # 缺陷：用户输入只有空格时返回空字符串，而不是统一的 Unknown。
    return value.strip()
```

`tests/test_username.py`：

```python
from demo.username import display_name


def test_blank_name_uses_unknown():
    assert display_name("   ") == "Unknown"
```

确认基线测试会失败：

```bash
python -m pytest tests/test_username.py -q
```

### 2. 在项目仓库启动 Agent

进入刚创建的 **项目仓库**，仓库所有者可以看到Fork下方的**设置**，点击**设置**打开：

```text
AI 设置 -> Agent Team
```

在这里**一键启动** Bugfix Agent(`devstar-agents/bugfix-agent`)，等待实例状态变为 **运行中** 且注册状态变为 **在线/已注册**。只有在线实例才能处理 Issue。

> 需要提前在 **AI设置**中配置模型API Provider、Base URL、Model 和 API Key。启动 Agent 的账号还需要拥有读取代码、创建分支、推送提交和创建 Pull Request 的权限。
> **API设置**和**Agent Team**都区分平台级（后台管理）、组织/用户级和项目仓库级的不同权限范围，遵守大范围覆盖小范围，小范围替代大范围，比如后台管理设置中配置了API则全平台可用，如果项目仓库设置中配置了API则用本项目中的配置替代后台管理中配置的API。为了降低复杂性，我们仅在项目仓库设置中配置API和启动Agent。

### 3. 创建 Bug Report

在演示项目中新建 Issue，填写确定的标题、现象、期望结果和测试命令：

标题：

```text
空白用户名应显示 Unknown，而不是空字符串
```

正文：

````markdown
## 问题现象

`display_name("   ")` 返回空字符串。

## 复现步骤

1. 调用 `demo.username.display_name`。
2. 传入只包含空格的字符串：`"   "`。
3. 执行回归测试。

## 实际结果

返回 `""`。

## 期望结果

空白用户名应返回 `"Unknown"`。

## 验证命令

```bash
python -m pytest tests/test_username.py -q
```

## 限制

- 只修改用户名显示逻辑及必要的测试。
- 不修改无关文件。
````

> 不要在 Issue、评论或代码中填写 API Key、Token 等凭据。

### 4. 触发分析并授权修复

创建 Issue 工单会自动触发分析，分析结果会在评论中列出可执行操作。

1. 阅读 Agent 返回的根因、修改范围和测试计划；
2. 确认没有问题后，勾选 **授权 Bugfix Agent 执行**；
3. 点击 **授权执行**按钮。

不要只勾选复选框而不点击按钮。复选框只是选择操作，按钮才会真正向 Agent 投递任务。

### 5. 查看 PR 和验证结果

Agent 会在目标项目的工作区中完成以下动作：

```text
读取 Issue 和源码
  -> 定位根因
  -> 修改代码
  -> 执行 Issue 中的测试命令
  -> 创建修复分支和 Pull Request
```

在 Issue 评论和 Pull Request 中确认以下结果：

- 有非空的代码 diff；
- 修改范围只涉及这个 Bug；
- `python -m pytest tests/test_username.py -q` 从失败变为通过；
- 评论中给出了测试退出码和关键结果；
- PR 链接、源分支和目标仓库正确。

这个示例成功时，`display_name("   ")` 会返回 `"Unknown"`，回归测试退出码为 `0`，并生成一个包含修复 diff 的 PR。

> Issue 越具体，Agent 越容易给出可验证的修复。只有一句“请修复这个问题”的 Issue 通常无法稳定完成。

## Agent 如何获得项目源码

Bugfix Agent 的模板仓库和项目仓库是分开的：

- 模板仓库保存 Agent 代码和启动配置；
- 项目仓库保存需要被修复的项目源码和测试；
- Issue 事件到达时，DevStar 为这次事件准备对应项目仓库的工作区；
- Agent 在该工作区中读取源码、修改文件并运行测试。

因此，组织级或全局级 Agent 也能处理不同项目，不会把模板仓库误当成业务源码。

Bugfix Agent 使用 DevStar 统一的 Agent Runtime：平台负责启动容器、注册、心跳、事件分发、权限和工作区，Agent 只负责缺陷分析、修改、测试和 PR 交付。

## 处理 Review 意见

PR 创建后，如果需要按 Review 意见继续修改：

1. 在 PR 或关联 Issue 中补充具体的 Review 意见；
2. 运行 Bugfix Agent 后续操作；
3. 勾选 **按 Review 意见继续修改当前 PR**；
4. 点击 **继续修改**。

Agent 会继续使用原修复分支，重新修改和验证，不会为同一问题创建无关的第二个 PR。

## 常见问题

### 实例一直是“连接中”或“未注册”

先不要创建 Issue。确认实例最终显示 **在线/已注册**；如果没有，检查模型配置、Agent 模板分支、容器日志和平台是否注入 Runtime 配置。

### 只有分析，没有 PR

这是正常的：分析和修改是两个授权阶段。确认诊断后，必须勾选授权操作并点击 **授权执行**。如果已授权仍没有 PR，检查是否产生真实 diff，以及测试是否因环境或依赖问题失败。

### Agent 找不到源码

确认 Issue 建在目标项目仓库，而不是 Bugfix Agent 模板仓库。组织级或全局级 Agent 会按 Issue 所属仓库准备工作区。

### PR 有了，但不知道是否修对

不要只看“PR 已创建”。打开 PR 的测试结果，确认 Issue 中原本失败的测试通过，并确认已有测试没有回归。

## 进一步阅读

- [Agent Team](AgentTeam)
- [创建一个新 Agent](CreateAgentTemplate)
- [Bugfix Agent 源码和 README](https://devstar.cn/devstar-agents/bugfix-agent)
