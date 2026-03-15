## 安装部署方法

```bash
curl -fsSL https://devstar.cn/install  | bash
devstar start # 运行命令部署 DevStar Studio
```
启动DevStar Studio后打开浏览器首先进入初始配置页面，如使用默认配置点击即可完成安装。

## 在Windows上安装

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

待添加