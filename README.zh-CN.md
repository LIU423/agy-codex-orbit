<div align="center">
  <img src="./assets/logo.svg" alt="Codex Orbit logo" width="64" height="64" />
  <h1>Codex Orbit</h1>
  <p>
    <strong>把 Antigravity 里的任务交给本地 Codex，在侧边面板看实时进度。</strong>
  </p>
  <p>
    <a href="./README.md">English</a> · <strong>简体中文</strong> · <a href="./README.zh-TW.md">繁體中文</a> · <a href="./README.ja.md">日本語</a>
  </p>
  <p>
    <a href="#工作原理"><img src="https://img.shields.io/badge/Antigravity-2.0%20MCP%20App-2563eb?style=flat-square" height="20" alt="Antigravity 2.0 MCP App" /></a> <a href="#快速开始"><img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-475569?style=flat-square" height="20" alt="Windows | macOS | Linux" /></a> <a href="#主要功能"><img src="https://img.shields.io/badge/Version-0.1.0-0ea5e9?style=flat-square" height="20" alt="Version 0.1.0" /></a> <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-16a34a?style=flat-square" height="20" alt="MIT License" /></a> <a href="https://github.com/LIU423/agy-codex-orbit/actions/workflows/ci.yml"><img src="https://github.com/LIU423/agy-codex-orbit/actions/workflows/ci.yml/badge.svg?branch=main" height="20" alt="CI" /></a>
  </p>
</div>

**Codex Orbit** 是 Google Antigravity 2.0 的 MCP App 插件。它让 Gemini 把写代码、排查问题、代码审查和联网调研交给本地 **OpenAI Codex CLI** 执行，同时提供一个侧边面板来跟踪输出、查看 5h/7d 额度，并直接向 Codex 追加指令。

![Codex Orbit 演示](./assets/screenshots/codex-orbit-demo.gif)

---

## 快速开始

### 前置条件
- **Google Antigravity 2.0**
- Git
- 本机有可执行的 **Codex CLI**，并已登录。可以用独立安装的 CLI，也可以用 Codex Desktop 或 VS Code 扩展自带的可执行文件，前提是 Orbit 能找到它。
- **Python 3.11+** *（无需安装 Node.js）*

### 用 Antigravity 安装

把这段提示词粘贴到 Antigravity 对话里：

```text
请按 https://github.com/LIU423/agy-codex-orbit 的 Quick Start，在这台电脑上安装并检查 Codex Orbit v0.1.0。请直接执行，只有需要我操作时再告诉我。
```

### 手动安装

**Windows (PowerShell)：**
```powershell
git clone --branch v0.1.0 https://github.com/LIU423/agy-codex-orbit.git
cd agy-codex-orbit
.\scripts\install.ps1
```
> 如果 `python` 不在 `PATH` 中，可传入 `-PythonBin C:\Path\To\python.exe`。

**macOS / Linux：**
```bash
git clone --branch v0.1.0 https://github.com/LIU423/agy-codex-orbit.git
cd agy-codex-orbit
./scripts/install.sh
```
> 如需指定 Python 路径，执行 `PYTHON_BIN=/path/to/python3 ./scripts/install.sh`。

安装脚本会将插件复制到 `~/.gemini/config/plugins/agy-codex-orbit/`，创建独立 `.venv`、生成 `mcp_config.json`，并自动执行 `--doctor` 自检。如果 **Codex Orbit** 没有立即显示，在 Antigravity 中重载插件或重启客户端即可。

<details>
<summary>手动运行环境自检（<code>--doctor</code>）</summary>

在界面中：点击顶栏 **⚙** → **运行自检**。

在终端中：
```powershell
# Windows
& "$HOME/.gemini/config/plugins/agy-codex-orbit/.venv/Scripts/python.exe" -u "$HOME/.gemini/config/plugins/agy-codex-orbit/server/delegate_cli.py" --doctor
```
```bash
# macOS / Linux
~/.gemini/config/plugins/agy-codex-orbit/.venv/bin/python -u ~/.gemini/config/plugins/agy-codex-orbit/server/delegate_cli.py --doctor
```
</details>

---

## 工作原理

Gemini 把任务交给本地 Codex（`codex exec` / `codex exec resume`），回合结束后收到一段简短的 JSON 摘要。实时日志、额度查询和追加指令都在 Orbit 面板里，不经过 Gemini。发起委派和接收摘要仍会占用 Gemini 的上下文，实际执行则用 Codex 的额度。

实时额度来自本机的 Codex 登录。取不到时，面板会显示本地日志里最近一次的额度记录。

```mermaid
flowchart TB
  G["Gemini (Antigravity)"]
  C["本地 Codex CLI"]
  S["本地日志与额度"]
  P["Codex Orbit 面板"]

  G -->|"任务简报"| C
  C -->|"精简 JSON 结果"| G
  C -->|"写入会话日志"| S
  S -->|"面板读取日志与额度"| P
  P -->|"直接追问"| C
  P -.->|"按需回传摘要"| G
```

### Gemini 和 Codex 之间会传什么？

Gemini 给本地 Codex CLI 写一份五段式任务简报：**目标**、**上下文与约定**、**边界**、**证据**和**验收标准**。仍然影响任务的决定可以写进上下文，也可以列成明确约束。不会把 Gemini 的整段对话传过去。

运行结束后，Orbit 把简短的 JSON 结果交回 Gemini。侧栏单独读取本地会话日志。后续可以在同一个 Codex 会话里接着做，只发新增指令。

<details>
<summary>示例：只读审查 README</summary>

这次在 Windows 上实测时，我们先排除了安装或运行应用，再让 Gemini 派单。派单请求没有重提这个决定，但 Gemini 把它写进了简报的 **Boundaries**。

![交接流程：发送简报、只读执行、在侧栏查看进度、回传 JSON](./assets/screenshots/orbit-handoff-flow.gif)

**Gemini → Codex**（实测简报，已隐去本机路径）

```text
Goal: Perform a static, read-only source review of the repository's current README to verify whether its handoff diagram matches the actual implementation.

Context & Contracts:
- Workspace: [local path omitted]
- Locate the handoff diagram in README.md (and check if any related README files exist, focusing on the current README's handoff diagram).
- Trace each participant, arrow, command, MCP call, state/file, and step in the diagram against the actual source files in the repository.

Boundaries (Do Not Touch):
- Strictly read-only static source review.
- Do NOT modify any files.
- Do NOT install packages, run setup scripts, or launch/run the app.

Evidence:
- Cite exact file paths, line numbers/ranges, symbol names, CLI flags, and MCP tool names/arguments observed in the source files.

Definition of Done & Review Criteria:
- Provide a clear verdict (matches / partially matches / diverges).
- Break down each part of the README handoff diagram and state whether it matches the implementation, citing the exact source evidence.
- Highlight any discrepancies, outdated labels, missing steps, or inaccuracies.
```

**Orbit → Gemini**（实测回传字段摘录，摘要已缩短）

```json
{
  "status": "completed",
  "isolation_mode": "read-only",
  "changed_files": [],
  "final_summary": "## Verdict: Partially matches"
}
```

</details>

---

## 主要功能

### 实时面板与 52 周统计
- **侧栏查看与直接追问**：支持左侧栏和右侧辅助栏，运行中的任务会自动聚焦。窄幅右侧栏会将列表收进抽屉，底部固定提供 Codex 直接追问输入框。
- **用量与热力图**：合并展示 Antigravity 委派的任务与直接运行的本地 Codex 会话，提供 52 周日历热力图（可按来源和 Token/会话数筛选，点日期看当天的会话）、模型分布、连续活跃天数以及高频改动文件。
- **会话阅读**：支持折叠 Prompt 和思考摘要、渲染 Markdown、默认折叠命令输出，改动文件标签点击后直接在 Antigravity 中打开。

<p align="center">
  <img src="./assets/screenshots/sidepane-followup.png" width="380" alt="Codex Orbit 侧边栏与底部直接追问输入框" />
</p>

### 按剩余额度切换模型
随附的 `codex-delegation` Skill 为 Gemini 提供任务委派规则。可在顶栏或对话中切换模式。**默认模型**（`gpt-6.2-sol`）和**升级模型**（`gpt-6.2-astra`）均可在 **⚙ 设置** 中从 `~/.codex/models_cache.json` 调整。

| 任务难度 | 节能 (`silent_low_cost`) | 均衡 (`ask`，默认) | 极致 (`silent_best`) |
| :--- | :--- | :--- | :--- |
| **轻量** | 默认模型 (`low`/`medium`) | 默认模型 (`medium`) | 默认模型 (`medium`) |
| **常规** | 默认模型 (`medium`) | 默认模型 (`medium` 审查 / `high` 编码) | 升级模型 (`high`) * |
| **复杂** | 默认模型 (`high`) | **展示实时 5h/7d 额度并请用户确认** | 升级模型 (`xhigh`) * |

*\* **低额度自动降级**（默认 5h 剩余 `< 15%` 触发，可在 `5%–50%` 调节）：`极致` 模式自动切回默认模型但保留目标推理强度；`均衡` 模式在升级确认时给出提醒；顶栏额度角标变为琥珀色或红色。*

### 工作区模式、联网搜索与进程控制
- **同目录协作（`workspace-write`，默认）**：Codex 直接修改当前工作区文件，适合串行交接，无需手动合并。
- **只读审查（`read-only`）**：排查问题或审查未提交改动，不修改任何文件。
- **Git worktree（`worktree`）**：在 `${PLUGIN_DATA}/worktrees` 为每个会话创建隔离目录，多轮 `resume` 自动复用；空闲目录可通过 **⚙ 设置 → 清理空闲 Worktree** 或 `--prune-worktrees` 清理。
- **联网搜索（`--web-search`）**：调用 Codex 原生 `--search` 能力，在 Git 或非 Git 目录都能做实时调研并输出带引用的 Markdown 报告。
- **停止与摘要回传**：可从面板一键终止受管任务的进程树，或在需要时将精简回合/会话摘要发回给 Gemini。

### Codex Desktop 同步
Orbit 给委派的会话加上 `agy: ` 标题前缀，并关联到对应的工作区项目。在兼容的 Codex Desktop 环境中，可以打开这条会话并接着做。

---

## 对话示例

在 Antigravity 中直接用自然语言发任务即可：

- **前后端分工**：*「让 Codex 在当前工作区完成 `/api/webhooks` 验签逻辑和 pytest 单测，之后你来接前端表单。」*
- **只读审查**：*「让 Codex 以只读模式审查当前未提交改动，重点看竞态和异常处理。」*
- **并行 worktree**：*「把解析器重构放到隔离 git worktree 里让 Codex 跑，我们这边继续改前端。」*
- **联网调研**：*「让 Codex 开启联网搜索查一下最新 MCP Apps 规范变动，把带引用的总结写到 `research/mcp-apps.md`。」*

---

## 配置

设置保存在 `${PLUGIN_DATA}/settings.json`，可在 **⚙ 设置** 或通过 `delegate_cli.py` 修改：

| CLI 参数 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `--set-routing-mode` | `ask` | `silent_low_cost`（节能）、`ask`（均衡）、`silent_best`（极致） |
| `--set-default-model` | `gpt-6.2-sol` | 默认模型（传 `""` 恢复默认） |
| `--set-escalation-model` | `gpt-6.2-astra` | 复杂/极致模式升级模型（传 `""` 恢复默认） |
| `--set-quota-guardrail` | `on` | `on` / `off`，开关 5h 低额度降级 |
| `--set-quota-threshold` | `15` | 5h 剩余额度触发阈值百分比（`5`–`50`） |
| `--get-settings` / `--doctor` / `--prune-worktrees` | — | 查看设置、运行环境自检、清理空闲 worktree |

### 环境变量
- `CODEX_ORBIT_CODEX_BIN`：`codex` 不在 `PATH` 中时显式指定路径。
- `CODEX_HOME`：覆盖 Codex 配置目录（默认 `~/.codex`）。
- `CODEX_ORBIT_DATA_DIR`：覆盖插件数据目录。

---

## 常见问题

- **`codex_cli` 检查失败**：确认本机已安装并登录 Codex CLI（`codex`），或设置 `CODEX_ORBIT_CODEX_BIN`。
- **额度显示来自本地缓存**：实时额度优先通过 `codex app-server` 获取；离线或未登录时会自动读取最近一次本地会话日志中的 `rate_limits`。
- **Codex Desktop 中没看到新建项目**：如果首次委派时 Codex Desktop 已经打开，重启客户端刷新即可。
- **在本地开发插件**：运行 `.\scripts\dev-link.ps1`（Windows）或 `./scripts/dev-link.sh`（macOS/Linux），详见 [docs/DEVELOPMENT.md](./docs/DEVELOPMENT.md)。

---

## 开发与测试

UI 构建（`ui/`）、开发模式链接（`dev-link.ps1` / `dev-link.sh`）和测试说明（`pytest -v`）见 [docs/DEVELOPMENT.md](./docs/DEVELOPMENT.md)。

在 Antigravity 终端中热刷新 MCP 服务：
- **Windows**：`.\scripts\refresh-mcp.ps1`
- **macOS / Linux**：`./scripts/refresh-mcp.sh`

## 路线图

- 发布到 PyPI，支持通过 `uvx` 或 `pipx` 一键安装。
- 在面板中查看 Git worktree 差异，并支持一键合并、丢弃或清理。
- 为每个委派任务增加超时、步骤数和预算上限，支持运行中中止或调整方向。
- 增加可插拔的 Agent 适配器，支持 Antigravity 与 Codex 之外的工具（如 Claude Code 和通用 MCP 客户端）。

## 开源协议

[MIT](./LICENSE)
