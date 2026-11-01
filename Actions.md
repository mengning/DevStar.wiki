
# DevStar Actions 概览

DevStar Actions 提供开箱即用的 CI/CD 工作流，并兼容 GitHub Actions 生态。

说明：

- 本文中的 “Actions” 指 DevStar 的 CI/CD 工作流功能；
- 本文中的 `actions` / `action` 指工作流中使用的动作（例如 `actions/checkout@v4` 、 `devstar-actions/pr-agent@main`等）。

## 安装与运行器配置

DevStar 安装时会默认启用全局 Actions Runner。你可以选择：

- 一键启动：在用户/仓库/组织/后台管理的设置中“工作流 / Actions”页面，拥有权限的用户可点击【创建新运行器】→【一键启动运行器】来快速创建对应作用域（个人/仓库/组织/全局）的 Actions Runner；
- 手动注册：在同一页面创建新运行器时复制 Registration Token，在目标机器或容器中使用该 Token 手动注册 Actions Runner。不同来源的 Token 对应不同的作用范围（个人/仓库/组织/全局）。

示例：使用 Docker 启动 Actions Runner

```bash
docker run --name devstar-actions-runner -d -e GITEA_RUNNER_NAME="devstar-actions-runner" -e GITEA_INSTANCE_URL=${YOUR_DEVSTAR_URL} \  
        -e GITEA_RUNNER_REGISTRATION_TOKEN=${YOUR_DEVSTAR_RUNNER_REGISTRATION_TOKEN} \
        -e GITEA_RUNNER_LABELS="Dockerfiles:docker://dynamic" -v /var/run/docker.sock:/var/run/docker.sock \
        devstar.cn/devstar/actions-runner:latest
```

> Dockerfiles:docker://dynamic 表示该Actions Runner 支持 `.devstar/workflows/` 的 job 配置 runs-on: [标签] 默认使用 .devstar/Dockerfile.[标签] 来构建镜像创建执行CI脚本的运行容器。


## 使用短链接的好处

在 `.devstar/workflows/` 下的工作流文件中使用不含域名的 actions 短链接时，DevStar Actions 会优先判断本平台是否存在同名仓库或镜像仓库：

- 若存在本地镜像仓库，则优先使用本平台镜像仓库，提升稳定性与速度；
- 否则默认使用 `github.com` 上的公开仓库。

示例：

```yaml
- name: 🔍 Check out repository code
   uses: actions/checkout@v4

- name: AI Review code
   uses: devstar-actions/pr-agent@main

- name: Report Test Results
   if: always() && github.event_name == 'pull_request'
   uses: actions/github-script@v6
```

## CI脚本的调试方法

DevStar 平台支持在线编辑并运行工作流以方便调试CI脚本：

1. 在项目仓库页面点击【工作流 / Actions】并进入目标工作流；
2. 点击右上角【编辑并运行工作流】，修改并即时执行，成功后可直接提交到仓库分支。

> 本地调试CI脚本参考[Github CLI](https://cli.github.com)、[Act](https://nektos.github.io/act/)、[GitHub Local Actions](https://sanjulaganepola.github.io/github-local-actions-docs/)。

## 智能化处理CI脚本执行错误（AI Actions）

DevStar 平台支持智能化处理CI脚本执行错误（AI Actions）：

- CI脚本执行错误事件会自动触发AI Actions智能分析错误日志，以创建工单（Issue）或PR评论的方式提交Bug Report，对于特定类型的错误事件会根据AI Actions配置自动触发CI重新执行。
- 手工触发AI Actions智能分析错误日志：打开/OWNER/REPO_NAME/actions/runs/WORKFLOW_NUMBER工作流页面，比如/devstar-admin/vitepress/actions/runs/1，点击【使用AI Actions分析】
- 配置AI Actions：打开/OWNER/REPO_NAME/settings/ai/actions，比如/devstar-admin/vitepress/settings/ai/actions，其中【仓库专属追加 - 错误识别与处理规则】可以自定义新的错误类型和处理规则，实现人工处理一个错误，AI Actions智能处理这一类错误。错误识别与处理规则举例如下：
```
[
  {
    "id": "network-failure",
    "recognition_prompt": "日志明确显示 timeout、connection refused、network unreachable 或 DNS 解析失败，且没有认证失败或来源不存在的证据。",
    "handling_prompt": "先根据失败地址和日志检查网络连通性及配置。若是仓库中固定写错的地址或其他需修改的配置，请修正后重新运行，此类问题平台不会自动重跑。若诊断为偶发或外部网络故障，平台可自动重跑一次并记录结果；重跑后仍失败则需人工排查。",
    "auto_action": "retry_workflow"
  },
  {
    "id": "action-auth",
    "recognition_prompt": "Runner 拉取外部 Action 失败，日志明确显示 authentication required、unauthorized、401、403 或 permission denied；不要把认证问题归为网络超时。",
    "handling_prompt": "请检查 CI 脚本是否可以正常访问该 Action；如果是外部 Action，可请平台管理员通过[管理后台 → Actions → Action 镜像仓库](../../-/admin/actions/action-repos)核对是否需要镜像。镜像不能代替认证与权限检查，镜像管理仅平台管理员有权限；不得在工单中披露认证凭据。"
  },
  {
    "id": "action-not-found",
    "recognition_prompt": "Runner 拉取外部 Action 失败，日志明确显示 repository not found、404 或指定版本不存在，且没有认证失败或网络超时的证据。",
    "handling_prompt": "核对 CI 脚本中的 Action 来源和版本；修正错误的引用，或请平台管理员通过[管理后台 → Actions → Action 镜像仓库](../../-/admin/actions/action-repos)核对并镜像该 Action，确认可用后重新运行。镜像管理仅平台管理员有权限。"
  }
]
```

## 自托管Runner及跨平台支持

您可以从[act_runner发布页面](https://gitea.com/gitea/act_runner/releases)下载二进制文件。 然而，如果您想使用最新的夜间构建版本，可以从[下载页面](https://dl.gitea.com/act_runner/)下载。

下载二进制文件时，请确保您已经下载了适用于您的平台（比如darwin即macOS、Windows、FreeBSD等）的正确版本。 您可以通过运行以下命令进行检查：

```
chmod +x act_runner
./act_runner --version
```
如果看到版本信息，则表示您已经下载了正确的二进制文件。然后可以通过大致如下命令注册自托管Runner。
```
./act_runner register --no-interactive --instance <instance_url> --token <registration_token> --name <runner_name> --labels <runner_labels>
```
> 注意：自托管Runner（act_runner）与DevStar平台内部集成的Actions Runner略有不同，比如Actions Runner支持Dockerfiles标签、支持actions短链接优先使用本平台镜像加速等。


