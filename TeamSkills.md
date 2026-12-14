# 在 DevContainer 和 Agent 中共享团队资源

团队可以在一个 Git 仓库里维护 Skill、工作规则、文档和 MCP 配置。项目只要在默认分支提交 `.devstar/team-skills.json`，这个项目的开发容器和 Agent Team 的 Agent 容器就会自动拿到选中的团队资源。维护者通过 PR 发布更新，容器会在一个轮询周期内同步，不需要重启。

DevStar 只负责把团队资源放进容器里的统一目录 `$HOME/.devstar/team-resources/`，并同步到“登记过的 Skill 目录”。DevStar 不内置任何 Agent 的适配：哪个工具从哪个目录读取 Skill，由安装这个工具的启动脚本或 Agent 模板登记。

## 准备团队资源仓库

资源按以下结构组织：

```text
skills/
└── embedded-debug/
    ├── SKILL.md
    ├── references/
    └── scripts/
rules/
└── AGENTS.md
docs/
├── board-setup.md
└── learnings/
    └── qemu-startup.md
mcp/
└── test-reports.json
```

每个 Skill 目录名使用小写字母、数字和连字符，例如 `embedded-debug`。部分工具只识别这种名称，含下划线的 Skill 不会同步到登记的目录，日志中会说明原因。Skill 的 `name` 要与目录名一致，`description` 用于说明何时使用。同目录下的脚本和参考文件会一起交付，Skill 中引用配套文件时以 `SKILL.md` 所在目录为起点。

通过普通 PR 审核和合并资源修改。默认分支发生错误时，可用 Git revert 撤销相应提交。

### 默认资源仓

项目没有指定资源仓时，DevStar 按以下顺序选择默认仓：

1. 实例配置 `[team_skills]` 中的 `DEFAULT_REPOSITORY`；
2. 当前平台上的 `templates/team-skills` 仓库（存在且非空时）；
3. 上级 DevStar（默认 devstar.cn）上的 `templates/team-skills`。

## 项目选择团队资源

在项目的**默认分支**提交 `.devstar/team-skills.json`。最简单的配置是一个空对象，表示使用默认资源仓的全部 Skill：

```json
{}
```

需要指定资源仓或只选部分资源时：

```json
{
  "repository": "https://devstar.example.org/firmware/team-resources.git",
  "branch": "main",
  "skills": ["embedded-debug"],
  "docs": true,
  "mcp": ["test-reports"]
}
```

- `repository` 省略或留空时使用默认资源仓，`branch` 省略时使用 `main`。
- `skills` 指定要安装的 Skill 目录名。省略时安装全部 Skill，设为 `[]` 时不安装 Skill。
- `docs` 设为 `true` 后同步 `docs/` 下的 Markdown 文档。
- `mcp` 指定要放入容器的 MCP 定义，每项对应资源仓里的 `mcp/<名称>.json`。
- 资源仓的 `rules/AGENTS.md` 总是同步。
- 设为 `"enabled": false` 后，DevStar 会移除它安装的团队资源，工具和项目自己的 Skill 保持原样。

平台读取的是项目默认分支上的配置。修改配置后合并到默认分支，容器会在下一个轮询周期内安装新选择的资源，并移除不再选择的资源。

### 资源仓的访问权限

- 当前平台上的资源仓，包括当前平台的 `templates/team-skills`，由容器使用自己的 `DEVSTAR_TOKEN` 读取，身份是容器所属的用户，不需要额外配置。该用户需要对资源仓有读取权限。
- 上级 DevStar（默认 `devstar.cn`）`templates` 组织下的公开资源仓，由平台提供内置只读凭据拉取。
- 其他平台或非 `templates` 组织的私有仓，可以在地址中引用变量/密钥，在拉取时替换，例如：

  ```json
  { "repository": "https://${TEAM_REPO_TOKEN}@git.example.org/team/team-resources.git" }
  ```

  变量TEAM_REPO_TOKEN需要通过 DevStar 设置变量/密钥提供。地址中不能直接使用明文密码或令牌。
- 地址只接受 HTTPS 或 SSH。当前平台可以使用HTTP。使用 SSH 时，需要在容器中为运行用户配置密钥和主机密钥。
- 管理员可以用 `ALLOWED_HOSTS` 限制可用的资源仓主机。未配置时只允许当前平台、默认资源仓和上级 DevStar 所在的主机。

拉取失败时，容器保留已安装的内容，并在日志中记录原因，不会影响开发或 Agent 运行。

## 资源放在哪里

每个容器把选中的团队资源统一存放在 `$HOME/.devstar/team-resources/`，内容与资源仓一致，不做格式转换：

```text
$HOME/.devstar/team-resources/
├── skills/          # 选中的 Skill
├── rules/           # rules/AGENTS.md
├── docs/            # docs 为 true 时同步的文档
├── docs-index.md    # 文档索引
├── mcp/             # 选中的 MCP 定义
├── skill-dirs       # 登记的 Skill 目录，每行一个
└── installed.json   # 安装记录
```

直接读取这个目录的 Agent（例如 DevStar 自己适配的 Agent）不需要任何登记。

## 让工具发现团队 Skill：登记目录

多数工具只从自己固定的目录发现 Skill，不会读取 `$HOME/.devstar/team-resources/`。把这个工具的 Skill 目录写进 `$HOME/.devstar/team-resources/skill-dirs`，DevStar 就会持续把团队 Skill 以普通文件的形式同步进去，目录名带 `devstar-` 前缀，例如 `devstar-embedded-debug/`：

- 新增、更新、删除 Skill 时，所有登记的目录都会跟着变化；
- DevStar 只删除自己同步过去的目录，工具和项目自带的 Skill、以及同名的非 DevStar 目录都不受影响；
- 从 `skill-dirs` 中删掉一行后，下一个轮询周期会清除同步到该目录的团队 Skill。

`skill-dirs` 每行一个绝对路径，或以 `$HOME/`、`~/` 开头的路径，以 `#` 开头的行是注释。

### 开发容器：在安装脚本中登记

开发容器里的 AI CLI 通常由启动脚本安装（**设置 → 开发容器 → 脚本管理**，例如 `DEVSTAR_INSTALL_CODEX_CLI`）。脚本维护者在安装脚本末尾追加一段登记即可。以下片段可以重复执行。

Codex CLI 从 `~/.agents/skills` 发现 Skill，全局指令文件是 `~/.codex/AGENTS.md`：

```sh
# DevStar 团队资源：登记 Codex 的 Skill 目录，并引用团队规则
mkdir -p "$HOME/.devstar/team-resources" "$HOME/.codex"
grep -qxF "$HOME/.agents/skills" "$HOME/.devstar/team-resources/skill-dirs" 2>/dev/null || echo "$HOME/.agents/skills" >> "$HOME/.devstar/team-resources/skill-dirs"
grep -qF "$HOME/.devstar/team-resources/rules/AGENTS.md" "$HOME/.codex/AGENTS.md" 2>/dev/null || echo "开始工作时，如果 $HOME/.devstar/team-resources/rules/AGENTS.md 存在，先读取并遵循其中的团队规则。" >> "$HOME/.codex/AGENTS.md"
```

Claude Code 从 `~/.claude/skills` 发现 Skill，全局指令文件是 `~/.claude/CLAUDE.md`：

```sh
# DevStar 团队资源：登记 Claude Code 的 Skill 目录，并引用团队规则
mkdir -p "$HOME/.devstar/team-resources" "$HOME/.claude"
grep -qxF "$HOME/.claude/skills" "$HOME/.devstar/team-resources/skill-dirs" 2>/dev/null || echo "$HOME/.claude/skills" >> "$HOME/.devstar/team-resources/skill-dirs"
grep -qF "$HOME/.devstar/team-resources/rules/AGENTS.md" "$HOME/.claude/CLAUDE.md" 2>/dev/null || echo "开始工作时，如果 $HOME/.devstar/team-resources/rules/AGENTS.md 存在，先读取并遵循其中的团队规则。" >> "$HOME/.claude/CLAUDE.md"
```

其他工具按同样的方式，把它读取 Skill 的目录和全局指令文件换成该工具文档中的位置。

> **注意**：DevStar 在执行启动脚本前会先对脚本内容做一次 shell 变量展开，此时脚本中自己定义的变量还没有值，会被替换为空。所以片段里只使用 `$HOME` 这类已有的环境变量，不要先定义变量再引用。

#### 镜像中预装的工具

工具不是通过安装脚本装上的（例如镜像里预装了 Codex），可以自己新增一个启动脚本，只做登记。例如新建名为 `TEAM_SKILLS_CODEX` 的启动脚本，内容为上面的 Codex 片段。也可以写进项目 `devcontainer.json` 的 `postCreateCommand`。

修改启动脚本后，需要重新创建开发容器才会执行；也可以在容器里直接运行一次登记片段，下一个轮询周期就会生效。

### 什么时候同步

- 开发容器创建和重启时，DevStar 在启动脚本执行之后启动后台的 `devstar-agent watch`，按 `POLL_INTERVAL` 检查更新。不打开 WebTerminal、只用 VS Code 或 SSH 连接也会同步。
- 打开 WebTerminal 时，如果 watch 没有在运行（例如容器是升级前创建的），会再拉起一次。
- Kubernetes 上的开发容器重启后，平台不会重新执行启动脚本。`$HOME` 不在持久卷上时，启动脚本装的工具和它们的登记会一起丢失；重新创建容器即可恢复。

### Agent Team 容器

DevStar 会在执行 Agent 模板的入口脚本前先尝试安装一次，再启动后台轮询。容器有 `timeout` 命令时，首次安装最多等待 30 秒。资源仓不可达时 Agent 照常启动。

团队资源会安装到统一目录。和开发容器一样，Agent 从自己的目录发现 Skill 时，可以由镜像预先写入 `$HOME/.devstar/team-resources/skill-dirs`，也可以在模板的入口脚本中登记。

入口脚本登记时，首次安装已经结束。如果后台轮询也已读取登记文件，新目录会在下一轮同步，默认间隔为 5 分钟。要在启动 Agent 前同步到新目录，在登记后执行一次 `devstar-agent watch --once`。单次同步与后台轮询共用安装锁。

```sh
# DevStar 团队资源：登记 Agent 的 Skill 目录并立即同步
mkdir -p "$HOME/.devstar/team-resources"
grep -qxF "$HOME/.agents/skills" "$HOME/.devstar/team-resources/skill-dirs" 2>/dev/null || echo "$HOME/.agents/skills" >> "$HOME/.devstar/team-resources/skill-dirs"
timeout 30 /usr/local/bin/devstar-agent watch --once </dev/null || true
```

#### Agent 模板自带的团队资源

Agent 模板仓库也可以提交 `.devstar/team-skills.json`，为这个 Agent 选择它工作所需的团队资源。Agent 处理某个项目时，模板的选择和项目的选择叠加生效：

- Skill 取两者的并集。任一方省略 `skills` 时表示全部 Skill。
- `docs` 任一方开启即同步。
- `repository` 和 `branch` 以项目为准。项目和模板指定了不同的资源仓时，忽略模板的选择。
- 项目设为 `"enabled": false` 时全部关闭。项目没有配置文件时，只使用模板的选择。

## 团队规则

团队规则同步到 `$HOME/.devstar/team-resources/rules/AGENTS.md`。上面的安装脚本片段已经在工具的全局指令文件里加了引用。也可以只对某个项目生效：在项目的 `AGENTS.md` 或 `CLAUDE.md` 中加入一条说明：

> 开始工作时读取 `$HOME/.devstar/team-resources/rules/AGENTS.md`，并在本任务中遵循其中的团队规则。

## MCP

选中的 MCP 定义按资源仓中的原样放在 `$HOME/.devstar/team-resources/mcp/<名称>.json`。各工具的 MCP 配置格式不同，DevStar 目前不把它们写入任何工具的配置。需要使用时，参考该工具的文档手动添加，例如在 Codex 的 `~/.codex/config.toml` 中添加对应的 `[mcp_servers.<名称>]`。

## 从旧版本升级

旧版本在项目中创建的 `.agents/skills/_devstar_team`、`.claude/skills` 下的链接，以及项目内的 `.devstar/team-resources/` 快照，会在容器创建、重启或打开 WebTerminal 时自动清除。DevStar 只删除它自己创建的链接和快照，项目自己的文件不受影响。

旧版本在 WebTerminal 中提供的 `codex`、`claude` 包装命令和 Codex 会话钩子已经移除，直接运行工具即可。

## 实例配置

管理员在 `app.ini` 中控制团队资源：

```ini
[team_skills]
ENABLED = true
; 项目未指定资源仓时优先使用的资源仓，留空时按“默认资源仓”一节的顺序选择
DEFAULT_REPOSITORY =
DEFAULT_BRANCH = main
; 允许的资源仓主机，逗号分隔。留空时只允许当前平台、默认资源仓和上级 DevStar 的主机
ALLOWED_HOSTS =
; 容器检查更新的间隔，最小 30s
POLL_INTERVAL = 5m
```

## 已知限制

开发容器的默认用户不是 `root` 时，安装脚本即使完成了登记，默认用户使用的工具也可能找不到团队 Skill。以 `root`（`-u 0`）运行的启动脚本会把登记写到 `/root/.devstar/team-resources/skill-dirs`，而 `devstar-agent watch` 以容器默认用户运行，只读取该用户 `$HOME` 下的登记并同步团队 Skill。

先在 `devcontainer.json` 的 `postCreateCommand` 或安装脚本中用 `id -un` 确认执行用户，再检查镜像和 `devcontainer.json` 的 `containerUser`，确认容器默认用户。`remoteUser` 可用来确认工具或终端会话使用的用户。

可以让镜像默认使用 `root`，或让安装脚本以实际运行 watch 的用户身份执行上面的登记片段，使 `skill-dirs` 写入该用户的 `$HOME`，登记工具实际读取的 Skill 目录。现有容器也可以用该用户身份直接运行一次登记片段。

## 常见问题

| 现象 | 处理方式 |
| --- | --- |
| 统一目录中没有团队资源 | 确认配置已合并到项目默认分支，再查看容器内的 `/tmp/devstar-team-skills.log`。 |
| 统一目录中有 Skill，但工具找不到 | 检查 `$HOME/.devstar/team-resources/skill-dirs` 是否登记了该工具读取 Skill 的目录；预装的工具需要自己登记。 |
| 日志提示拉取失败或认证失败 | 检查资源仓地址和分支，确认容器所属用户对资源仓有读取权限；其他平台的私有仓检查地址中引用的环境变量是否已提供。 |
| 日志提示主机不被允许 | 请管理员把资源仓主机加入 `ALLOWED_HOSTS`。 |
| 日志提示忽略了某个 Skill 目录 | 登记的路径需为绝对路径或以 `$HOME/` 开头，且不能是 `$HOME` 本身或统一目录内部。 |
| 某个 Skill 被跳过 | Skill 目录名需为小写字母、数字和连字符；或目标位置已有同名目录且不是 DevStar 安装的，请调整名称。删除冲突目录后，下一个轮询周期会自动补装。 |
| Agent 没有团队资源 | 确认 Agent 只订阅了一个仓库，并检查项目的 `.devstar/team-skills.json` 是否设置了 `"enabled": false`。 |
| 找不到 `devstar-agent` | 重新打开 WebTerminal 或重启容器，平台会补齐当前版本。 |
