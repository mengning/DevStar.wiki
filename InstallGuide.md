## 安装部署方法

```bash
curl -fsSL https://devstar.cn/install  | bash
devstar start # 运行命令部署 DevStar Studio
```
启动DevStar Studio后打开浏览器首先进入初始配置页面，如使用默认配置点击即可完成安装。

从模板创建项目(比如base模板项目)可以获得包含:

- 基于Web的AI助手及内置的MCP Server
- 支持多种操作系统的Dockerfiles（.devstar/Dockerfiles.OS-TAG）;
- 立即可用的CI/CD工作流模板（.devstar/workflow/*.yaml）可以运行在多种操作系统的Dockerfiles之上；
- 立即可用的开发容器，基于您选择的默认操作系统OS-TAG的Dockerfiles构建生成。
- 在项目设置中添加开发容器启动脚本，可以默认安装Claude Code、OpenClaw、OpenCode等主流AI CLI工具；
- 通过IDE克隆仓库到本地或IDE进入远程开发容器均可智能完成IDE与DevStar平台的衔接配置。

## 在Windows WSL上安装

如果您是在Windows环境下，请在cmd命令行下先运行如下命令：
```
powershell wsl --install -d Ubuntu-20.04
```
如果以上命令无法自动完成安装WSL，可以手动执行如下两条命令后，再尝试安装。
```
dism.exe /Online /Enable-Feature /FeatureName:Microsoft-Windows-Subsystem-Linux /All /LimitAccess /All
dism.exe /Online /Enable-Feature /FeatureName:VirtualMachinePlatform /All /LimitAccess
```
> 在Windows上安装DevStar依赖WSL（Windows Subsystem Linux），通过WSL进入Ubuntu-20.04后，参见上一小节安装部署方法。

## 在macOS上安装

打开终端参照本文开头安装部署即可。

## 在鸿蒙电脑融合开发引擎上安装

在HarmonyOS 6.0.0的应用商店 > 我的 > 应用尝鲜 中找到“融合开发引擎”，进入openEuler终端环境中参照本文开头安装部署即可。

## 在云原生（K8s）环境上安装

请联系contact@mengning.com.cn

## 安装部署过程遇到问题

* 请将您遇到的问题及错误信息评论到：https://github.com/mengning/DevStar/issues/3