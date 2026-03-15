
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


