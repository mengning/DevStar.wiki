# DevStar 用户指南

DevStar 用于托管项目、讨论需求、评审代码和运行 CI；默认提供新工单简要分析，Agent 协作按需使用。使用现有 DevStar 站点时，无需自行安装。

## 第一次使用

1. **进入站点并登录**：自建站点先按[安装指南](InstallGuide)完成安装和账户设置；使用团队站点时向管理员获取地址和账号。
2. **准备项目**：创建或导入一个仓库。只使用工单可先建空仓库；需要 Agent 提交 PR 时，仓库须已有提交和默认分支。
3. **使用 AI 和 Agent**：创建工单可使用 [AI Issues 简要分析](AI-Issues)。需要 Agent 回复结果或提交 PR 时，按 [Agent Team 使用指南](AgentTeam)启动实例并提出任务。

## 自建站点入口

```bash
curl -fsSL https://devstar.cn/install | bash
devstar start # 运行命令部署 DevStar Studio
```
- [安装部署方法详解](InstallGuide)
- [版本更新说明](ReleaseNotes)

安装后登录、打开项目并新建工单即可使用内置分析；自定义 AI 配置是可选项。无需阅读源码、编译项目或制作 Agent 模板才能使用站点。

## 文档目录

- [DevStar Chatbot](Chatbot)
   - 网页 / 飞书 / 微信的配置、仓库选择、创建工单与功能边界

- [AI Issues](AI-Issues)
   - 新建工单的简要分析开关、处理提示词及正文草案

- [Agent Team](AgentTeam)
   - [Bugfix Agent](BugfixAgent)
      - 从项目仓库设置 -> AI设置 -> Agent Team 一键启动Agent
      - 使用 Issue 触发分析、授权修复并生成 PR
   - [Spec Agent](SpecAgent)
      - 从需求 Issue 准备规格变更，授权创建 PR，并按评审意见修订原 PR

- [DevContainer容器化开发环境](DevContainer) 
   - 配置和启用claude、gemini、codex、opencode、qwen、iflow等AI CLI命令的方法
   - 支持将DevContainer Web端口转发到平台特定URL上，便于Web相关项目的线上开发调试

- [云端协同调试（DevContainer + RemoteDebug）](RemoteDebug)
   - 适用于基于 DevStar DevContainer 的嵌入式开发项目，项目在 DevContainer 中编译，QEMU、OpenOCD、J-Link GDB Server 或真实设备服务运行在开发者电脑上，DevStar负责在两端之间转发调试流量和固件产物。
   - 支持[DevContainer容器化开发环境](DevContainer) 配置和启用claude、gemini、codex、opencode、qwen、iflow等AI CLI完成云端协同调试

- [Actions — 开箱即用的CI/CD解决方案](Actions) : 
   - 一键启动Actions Runner
   - 支持在线调试CI脚本
   - 支持智能化处理CI脚本执行错误（AI Actions）
   - 支持复用DevContainer容器作为CI脚本的执行环境
   - 兼容Github Actions CI脚本语法等

- [内置MCP Server](MCPServer) : 说明 MCP Server 的功能及快速上手（包含插件与手动配置步骤）；适合需要将 AI 助手接入 DevStar 的用户。
- [TeamSkills 共享团队 Agent 资源](TeamSkills)在不同团队成员和不同项目的 Agent 会话中共享 Skill、规则、文档和 MCP 工具。

## 开发自己的 Agent

使用现有 Agent 不需要阅读本节。开发者参见[创建 Agent 模板与 Runtime 接口](CreateAgentTemplate)。

更多文档和示例会持续补充，欢迎贡献或提 [issue](https://github.com/mengning/DevStar/issues/new/choose)。
