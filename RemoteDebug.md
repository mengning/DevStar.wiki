## 云端协同调试（DevContainer + RemoteDebug）

适用于基于 DevStar DevContainer 的嵌入式开发项目，项目在 DevContainer 中编译，QEMU、OpenOCD、J-Link GDB Server 或真实设备服务运行在开发者电脑上，DevStar负责在两端之间转发调试流量和固件产物

典型分工如下：

- **DevContainer**：编译程序、保存符号文件、运行 GDB 或 IDE 调试客户端。
- **Debugging Host**：运行 QEMU、OpenOCD、J-Link GDB Server、`gdbserver` 或其他本地调试服务。
- **DevStar**：在两端之间建立经过当前 DevContainer 精确绑定的反向通道。

这与DevContainer中的 Web 端口转发方向相反：Web 端口转发是从浏览器访问容器内服务；云端协同调试是容器内的 GDB 访问本地主机的调试服务。


### 快速开始

- 在DevStar平台右上角选择【从模板创建仓库】,然后选择embedded项目作为模板创建新项目；
- 新项目中即包含了RemoteDebug相关配置，安装如下说明完成云端协同调试（DevContainer + RemoteDebug）环境配置。

### 1. 在项目中声明调试端口

在仓库根目录创建 `.devstar/remote-debug.json`。`ports` 声明DevContainer与Debugging Host两端统一使用的GDB端口；下面以 `21234` 为例：

```json
{
  "ports": [21234]
}
```

如果还需要把容器内的构建产物同步到 Debugging Host，可同时配置 `sync`：

```json
{
  "ports": [21234],
  "sync": {
    "enabled": true,
    "artifactPath": "build/app.elf"
  }
}
```

字段说明：

- `ports`：本地主机调试服务监听的端口列表。端口必须与后续启动的 QEMU、OpenOCD、J-Link GDB Server 或其他 gdb-server 一致。
- `sync.enabled`：启用容器到本地的构建产物同步。
- `sync.artifactPath`：相对于仓库根目录的产物路径，例如 `build/app.elf`。

提交配置后创建或重建 DevContainer。平台会据此注入调试入口和统一的 `devstar` CLI。

### 2. 准备两端环境

DevContainer 中需要具备与目标架构匹配的 GDB 客户端和符号文件。例如 ARM 裸机项目通常使用 `gdb-multiarch` 或 `arm-none-eabi-gdb`。

Debugging Host 需要具备：

- 实际调试服务，例如 QEMU、OpenOCD、J-Link GDB Server 或 `gdbserver`。
- 如果启用固件同步，还需要在同一主机上运行手动 Host client 或 DevStar 插件，以维护本地缓存。

### 3. 启动 Remote Debug

进入目标 DevContainer 的 WebTerminal，执行：

```bash
devstar remote-debug
```

终端会输出一条 Bash / zsh 命令和一条 PowerShell 命令。将**与 Debugging Host 系统匹配的那一条**复制到该本地主机执行：

- Linux / macOS：执行输出的 `curl ... | bash` 命令。
- Windows PowerShell：执行输出的 `irm ... | iex` 命令。

该命令会创建本次Remote Debug会话，并输出带一次性授权码的Host启动命令。Host client与DevContainer内runtime分别通过WebSocket连接DevStar Relay Hub；命令保持运行即表示本地通道保持可用。

也可以通过 DevStar 插件打开项目。插件会自动建立同类通道，此时不需要再手动执行 `devstar remote-debug`。

同一DevContainer同一时间只应保留一条活动Remote Debug会话。若提示已有活动会话，请继续使用现有Debugging Host上的连接，或先停止旧连接后再重试。

### 4. 在 Debugging Host 启动调试服务

本地调试服务必须监听 `.devstar/remote-debug.json` 中声明的端口。例如，使用 QEMU 的 GDB stub 时可以监听 `21234`：

```bash
qemu-system-<arch> \
  <qemu-machine-and-firmware-arguments> \
  -S -gdb tcp::21234
```

`-S` 使 QEMU 在复位后暂停，等待 GDB 连接；`-gdb tcp::21234` 使其监听配置中的本地端口。

对于硬件调试，可在 Debugging Host 上启动 OpenOCD 或 J-Link GDB Server，并确认其监听同一个端口。例如 OpenOCD 常见配置为：

```bash
openocd -f interface/<adapter>.cfg -f target/<target>.cfg
```

请以实际工具输出为准确认端口；如果其默认端口不是 `21234`，应同步修改 `.devstar/remote-debug.json`，然后重建 DevContainer。

### 5. 从 DevContainer 发起调试

平台会向容器注入 `DEVSTAR_RELAY_DEBUG_ENDPOINT`。它是容器侧统一调试入口，不需要手工填写 Debugging Host 的 IP 地址：

```bash
echo "$DEVSTAR_RELAY_DEBUG_ENDPOINT"
```

以 GDB 为例，在 DevContainer 中加载符号文件并连接远端：

```bash
gdb-multiarch build/app.elf
```

```gdb
target remote 127.0.0.1:21234
```

也可以一次执行：

```bash
gdb-multiarch build/app.elf \
  -ex "target remote $DEVSTAR_RELAY_DEBUG_ENDPOINT"
```

其中 GDB 客户端、ELF 路径应替换为项目实际值，例如 `riscv64-unknown-elf-gdb`、`arm-none-eabi-gdb` 或其他工具链提供的 GDB。

使用 VS Code 的 C/C++ 调试配置时，可将远端地址设置为容器环境变量：

```json
{
  "type": "cppdbg",
  "request": "launch",
  "name": "Remote GDB",
  "program": "${workspaceFolder}/build/app.elf",
  "MIMode": "gdb",
  "miDebuggerPath": "/usr/bin/gdb-multiarch",
  "miDebuggerServerAddress": "${env:DEVSTAR_RELAY_DEBUG_ENDPOINT}"
}
```

对于 QEMU gdb stub、OpenOCD 和 J-Link GDB Server 这类远程 GDB 服务，应使用 `request: "launch"` 并设置 `miDebuggerServerAddress`；不要把它改成针对容器内本地进程的 `attach` 配置。

### 6. 同步构建产物到 Debugging Host（可选）

启用了 `sync` 后，在 DevContainer 完成构建再执行：

```bash
devstar sync
```

该命令会把 `artifactPath` 指定的文件发送到当前 Debugging Host 的本地 artifact cache。成功时会输出同步成功信息；bootstrap 输出中也会给出本次本地缓存路径。随后可由 QEMU、烧录工具或其他本地工具使用该文件。

### 常见问题

#### `devstar remote-debug` 不存在

确认仓库根目录存在 `.devstar/remote-debug.json`，并重新进入WebTerminal；普通项目不会注入此命令。

#### GDB 无法连接或连接立即断开

按以下顺序检查：

1. Debugging Host 上的 QEMU、OpenOCD、J-Link GDB Server 或 `gdbserver` 是否仍在监听配置端口。
2. 手动Host client或DevStar插件建立的连接是否仍在运行。
3. 容器内 `echo "$DEVSTAR_RELAY_DEBUG_ENDPOINT"` 是否有值。
4. `.devstar/remote-debug.json` 中的 `ports` 是否与本地调试服务端口一致。

#### `devstar sync` 不存在或失败

确认 `.devstar/remote-debug.json` 中已启用 `sync`，并在修改配置后重建DevContainer。同步前还应确认产物文件已经存在，以及Host Relay已经就绪。