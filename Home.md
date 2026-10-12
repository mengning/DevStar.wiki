## 快速开始

```bash
curl -fsSL https://devstar.cn/install | bash
devstar start # 运行命令部署 DevStar Studio
```
- [安装部署方法详解](InstallGuide)
- [Release Notes](ReleaseNotes)

## 文档目录

- [DevStar Chatbot](Chatbot)
   - 网页 / 飞书 / 微信的配置、仓库选择、创建工单、AI Step 与功能边界

- [Agent Team](AgentTeam)
   - [DevStar平台兼容Agent规范](AgentSpec)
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

- [Actions — 开箱即用的CI/CD解决方案](Actions) : 
   - 一键启动Actions Runner
   - 支持在线调试CI脚本
   - 支持复用DevContainer容器作为CI脚本的执行环境
   - 兼容Github Actions CI脚本语法等

- [内置MCP Server](MCPServer) : 说明 MCP Server 的功能及快速上手（包含插件与手动配置步骤）；适合需要将 AI 助手接入 DevStar 的用户。

更多文档和示例会持续补充，欢迎贡献或提 [issue](https://github.com/mengning/DevStar/issues/new/choose)。
