# Bugfix Agent 测评操作指南

本文说明如何在自建的 DevStar 平台上，使用 [mengning/bugfix-agent-benchmark](https://github.com/mengning/bugfix-agent-benchmark)（`v0.1.0`）评测 Bugfix Agent 在 SWE-bench Lite（300 题）上的修复能力，并整理评测数据。

本文以 [Bugfix Agent `v0.1.0`](https://devstar.cn/devstar-agents/bugfix-agent) 为例。测自定义 Agent 时，在 DevStar 准备对应容器，并按文末约定替换第三节的启动命令。

**整体流程：在 DevStar 准备容器 → 获取固定版本的题库 → Benchmark 直接调用 Agent 生成补丁 → 使用 DevStar 的 Docker 运行官方评分。**

---

## 一、环境准备

全部命令都在 DevStar 的 Benchmark 仓库内通过 Web Terminal 执行。生成和评分可以部署在同一台 DevStar 服务器上。

| 阶段 | 在哪里操作 | 需要准备什么 |
| --- | --- | --- |
| **1. 生成补丁** | 待测 Agent 容器的 Web Terminal | 示例 Agent 镜像自带 Python 3.12、Git 和 Agent 依赖，可访问 GitHub 与模型 API |
| **2. 官方评分** | 评分 DevContainer 的 Web Terminal | Python 3.10+（含 `venv`）、Git，可下载数据集，并连接能拉取和运行测试镜像的 DevStar Docker 服务 |

评分容器使用独立的 Benchmark 工作区，数据集缓存也保存在只有评分容器能访问的位置。两个容器通过管理员配置的共享交接目录传递题目输入和补丁产物。发送端先把文件放入交接目录，接收端再复制到自己的 Benchmark 工作区。

---

- [如何安装DevStar平台](InstallGuide)

## 二、在 DevStar 配置评测仓库和 Agent

按下面 4 步在 DevStar 平台操作：

### 1. 导入评测仓库
打开 DevStar，选择 **迁移外部仓库**，导入：

```text
https://github.com/mengning/bugfix-agent-benchmark.git
```

### 2. 配置模型
在刚导入的 `bugfix-agent-benchmark` 仓库中，打开 **设置 → AI 设置**，配置你自己的或团队授权使用的模型服务地址、模型 ID 和 API Key。示例 Agent 的 `v0.1.0` 镜像要求 AI 设置中的模型 ID 填 `deepseek-flash`。测评报告里的 `DeepSeek-V4.1-Flash-1017` 是该次测评使用的后端模型版本。

### 3. 打开生成和评分终端

- **生成终端**：在 [Agent Team](AgentTeam) 添加并启动示例 Bugfix Agent `v0.1.0`，打开它的 Web Terminal。此步骤准备执行环境，容器提供 Agent 代码、依赖和模型配置。
- **评分终端**：在 Benchmark 仓库的[开发容器](DevContainer)页面打开管理员配好 Docker 的评分容器。先执行 `python3 --version` 和 `docker info`，确认 Python 至少为 3.10，且能看到 Docker 的 `Server` 信息。

### 4. 固定 Benchmark 版本

在两个终端各自的 `bugfix-agent-benchmark` 仓库根目录运行：

```bash
git fetch --no-tags https://github.com/mengning/bugfix-agent-benchmark.git refs/tags/v0.1.0 &&
  git checkout --detach FETCH_HEAD
```

第三节生成补丁时会使用第 2 步配置的模型，并产生模型调用费用。

---

## 三、准备题库并生成补丁

### 1. 在评分终端准备题库

```bash
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install -e '.[datasets]' 'swebench==4.1.0'

python3 scripts/fetch_swe_bench.py \
  --revision b0dde1093fe417d83b7184254edf8199c1f0dff5 \
  --instances-file datasets/swe-bench-lite/full-300.txt \
  --output .benchmark/datasets/swe-bench-lite-test.jsonl
```

只将 `.benchmark/datasets/swe-bench-lite-test.jsonl` 交给生成容器，放在同一相对路径。这个文件只包含题目输入和基准提交。完整数据集的下载缓存留在评分容器。

### 2. 在 Agent 终端生成补丁

回到 Agent 的 Web Terminal，在 Benchmark 仓库根目录直接运行脚本。生成终端使用 Agent 镜像已安装的依赖，Benchmark 脚本可以直接运行。

如果 Agent 需要在生成阶段运行目标仓库的测试，请在生成容器中准备与基准提交兼容的测试依赖，并在运行 Benchmark 时使用对应的 Python 环境。

DevStar 会将仓库的模型配置注入 `LLM_API_KEY`、`LLM_BASE_URL` 和 `LLM_MODEL`。如果未自动注入，先检查仓库 AI 设置并重新启动容器。也可以在当前终端设置缺少的变量，密钥可用 `read -rs LLM_API_KEY && export LLM_API_KEY` 输入，避免写进命令历史。

```bash
export PYTHONPATH="${AGENT_REPO_PATH:-/opt/bugfix-agent}${PYTHONPATH:+:$PYTHONPATH}"
export BUGFIXAGENT_LLM_API_KEY="${LLM_API_KEY:?请先配置 DevStar 模型密钥}"
export BUGFIXAGENT_LLM_BASE_URL="${LLM_BASE_URL:?请先配置 DevStar 模型地址}"
export BUGFIXAGENT_LLM_MODEL="${LLM_MODEL:?请先配置 DevStar 模型 ID}"

python3 -c 'import bugfix_agent.evaluate, openjiuwen'

python3 scripts/run_swe_bench_agent.py \
  --dataset-file .benchmark/datasets/swe-bench-lite-test.jsonl \
  --adapter command \
  --agent-command 'python3 -m bugfix_agent.evaluate' \
  --model-name bugfix-agent \
  --run-id swe-lite-full
```

`--adapter command` 让 Benchmark 逐题准备基准源码，直接以子进程启动 `python3 -m bugfix_agent.evaluate`，并收集该进程输出的补丁文件。`--model-name` 是结果标签，实际模型由 DevStar 的 AI 设置决定。

本轮的题目清单、补丁和生成状态分别写到 `results/swe-lite-full/` 下的 `instances.txt`、`patches/` 和 `run.json`。

> **提示：**
> - **试跑一题**：把 `--run-id` 改成 `swe-lite-smoke`，并加上 `--max-cases 1`。确认能生成非空补丁后再跑全量。
> - **中断续跑**：确认上一次评测命令已退出后，用相同参数加 `--resume`。已有非空补丁的题目会跳过，失败或未完成的题目会重试。

---

## 四、在评分终端运行官方测试

生成结束后，将 `results/swe-lite-full/instances.txt` 和 `results/swe-lite-full/patches/` 放到评分工作区的相同相对路径。若评分终端已通过共享目录看到这些产物，可直接使用。

在评分 Web Terminal 执行以下命令。先根据本轮的题目清单导出评分数据，再运行官方评分。含参考补丁和测试补丁的评分数据留在评分容器。官方评分器通过 DevStar 提供的 Docker 服务复用已有镜像、拉取缺少的镜像，并运行测试容器。

```bash
. .venv/bin/activate
run_id=swe-lite-full

python3 scripts/fetch_swe_bench.py \
  --revision b0dde1093fe417d83b7184254edf8199c1f0dff5 \
  --instances-file "results/$run_id/instances.txt" \
  --output ".benchmark/scoring/$run_id-input.jsonl" \
  --scoring-output ".benchmark/scoring/$run_id.json" &&

python3 scripts/grade_swe_bench.py \
  --dataset ".benchmark/scoring/$run_id.json" \
  --instances-file "results/$run_id/instances.txt" \
  --patch-dir "results/$run_id/patches" \
  --model-name bugfix-agent \
  --run-id "$run_id" \
  --max-workers 1 \
  --allow-empty
```

`run_id` 和 `--model-name` 与第三节保持一致。试跑一题时使用 `swe-lite-smoke` 对应的产物。`--allow-empty` 会将没生成补丁的题目计入本轮总题数。

---

## 五、查看分数与整理自己的测评数据

### 1. 看懂官方评分结果

在评分 Web Terminal 中运行下面命令查看最终成绩：

```bash
python3 -m json.tool results/swe-lite-full/score.json
```

重点看三个字段：`passed`（通过题数）、`total`（总题数，全量应为 300）和 `pass_rate`（通过率，小数表示，如 `0.7` 即 `70.0%`）。**只有官方评分状态为 `resolved` 才算修复成功。**

| 逐题状态 | 含义 |
| --- | --- |
| `resolved` | 目标缺陷修复成功，且原有回归测试全部通过 |
| `unresolved` | 已评分，但未达到官方通过条件 |
| `empty_patch` | Agent 没有生成有效补丁 |
| `error` / `incomplete` | 评分过程出错或中断（先排查 Docker/镜像/网络） |

想查某一道错题的具体原因，看这几个文件：

| 文件位置 | 里面是什么 |
| --- | --- |
| `results/swe-lite-full/score.json` | 总分和每道题的最终状态 |
| `results/swe-lite-full/run.json` | 本轮运行配置和逐题补丁生成状态 |
| `results/swe-lite-full/patches/` | Agent 写出来的每一份代码补丁 |
| `results/swe-lite-full/cases/` | 逐题输入、Agent 产物和生成结果 |
| `logs/run_evaluation/swe-lite-full/<model-name>/<instance_id>/` | SWE-bench 4.1.0 的逐题 `report.json` 和 `test_output.txt` |

### 2. 如何整理一份清晰的测评报告

跑完分以后，建议按下面 **5 步**整理自己的 Agent 测评数据（可参考 [Bugfix Agent 仓库](https://devstar.cn/devstar-agents/bugfix-agent) 的展示方式）：

1. **汇总核心通过率（讲清口径）**：
   - 把 300 题拆成 **修复通过（`resolved`）**、**测试未通过（`unresolved`）**、**无有效评分（环境错误 / Agent 错误 / 空补丁）** 三档；
   - 写明是**单次全量运行**还是**多次重跑择优汇总**，两种口径不要混为一谈。
2. **统计资源消耗与耗时**：如果另行采集了模型用量和逐题耗时，可计算平均 Token、估算平均费用，以及耗时中位数和 P95。注明统计是否包含重跑、镜像拉取和官方评分。当前版本的 `run.json` 不包含这些指标。
3. **分仓库看强弱项**：
   - 统计各个开源仓库的 `通过 / 总数`（其中 Django 114 题、SymPy 77 题占比最大）；如果某个仓库全部在环境准备阶段报错，单独标出，别误判成 Agent 代码能力问题。
4. **分析错题原因**：
   - 对照官方测试日志，区分是 **目标测试没过（修得不彻底）**、**回归测试没过（改坏了旧功能）** 还是 **两类都没过**；
   - 有模型调用记录时，对比通过题与失败题的 Token 消耗和是否用满调用上限，排查 Agent 是否反复执行同类操作。
5. **附上复现配置清单**：
   - 记录：**数据集与 revision、评测框架版本（`bugfix-agent-benchmark v0.1.0`）、被测 Agent 仓库与 Release 版本、DevStar 版本、模型名称、调用次数上限、官方评分器版本（`swebench==4.1.0`）**。

> 已有的评测结果和统计口径见 [Bugfix Agent 仓库](https://devstar.cn/devstar-agents/bugfix-agent)。使用本手册重跑时，以本轮 `score.json` 为准。

---

## 附录：接入自定义 Agent 的要求

自定义 Agent 在 DevStar 容器内提供一个可执行的启动命令，并在第三节替换 `--agent-command`。Benchmark 通过 `BENCHMARK_CASE_ID`、`BENCHMARK_CASE_FILE` 和 `BENCHMARK_WORKSPACE` 传入题目 ID、题目文件和源码目录。Agent 将包含非空 `patch` 字段的 JSON 写到 `BENCHMARK_ARTIFACT_FILE` 后，以退出码 `0` 结束。`patch` 使用统一 diff 格式，例如 `{"patch": "diff --git ..."}`，其中省略号处填实际的补丁内容。
