<div align="center">
  <img src="./assets/logo.svg" alt="Codex Orbit logo" width="64" height="64" />
  <h1>Codex Orbit</h1>
  <p>
    <strong>Delegate tasks from Antigravity to local Codex and follow them in a side panel.</strong>
  </p>
  <p>
    <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-TW.md">繁體中文</a> · <a href="./README.ja.md">日本語</a>
  </p>
  <p>
    <a href="#how-it-works"><img src="https://img.shields.io/badge/Antigravity-2.0%20MCP%20App-2563eb?style=flat-square" height="20" alt="Antigravity 2.0 MCP App" /></a> <a href="#quick-start"><img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-475569?style=flat-square" height="20" alt="Windows | macOS | Linux" /></a> <a href="#features"><img src="https://img.shields.io/badge/Version-0.1.0-0ea5e9?style=flat-square" height="20" alt="Version 0.1.0" /></a> <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-16a34a?style=flat-square" height="20" alt="MIT License" /></a> <a href="https://github.com/LIU423/agy-codex-orbit/actions/workflows/ci.yml"><img src="https://github.com/LIU423/agy-codex-orbit/actions/workflows/ci.yml/badge.svg?branch=main" height="20" alt="CI" /></a>
  </p>
</div>

**Codex Orbit** is an MCP App plugin for Google Antigravity 2.0. It lets Gemini hand off coding, debugging, review, and web research tasks to your local **OpenAI Codex CLI**, while giving you a side panel to follow progress, check 5h/7d quota, and send follow-ups directly to Codex.

![Codex Orbit demo](./assets/screenshots/codex-orbit-demo.gif)

---

## Quick Start

### Prerequisites
- **Google Antigravity 2.0**
- Git
- **A local Codex executable**, signed in. The standalone CLI works, as does the executable bundled with Codex Desktop or the VS Code extension if Orbit can find it.
- **Python 3.11+** *(Node.js is not required)*

### Install from Antigravity

Paste this into an Antigravity chat:

```text
Follow the Quick Start at https://github.com/LIU423/agy-codex-orbit to install and check Codex Orbit v0.1.0 on this computer. Run the steps yourself and let me know only if you need me to do something.
```

### Install manually

**Windows (PowerShell):**
```powershell
git clone --branch v0.1.0 https://github.com/LIU423/agy-codex-orbit.git
cd agy-codex-orbit
.\scripts\install.ps1
```
> Pass `-PythonBin C:\Path\To\python.exe` if `python` is not on `PATH`.

**macOS / Linux:**
```bash
git clone --branch v0.1.0 https://github.com/LIU423/agy-codex-orbit.git
cd agy-codex-orbit
./scripts/install.sh
```
> Pass `PYTHON_BIN=/path/to/python3 ./scripts/install.sh` to use a specific Python binary.

The installer copies the plugin to `~/.gemini/config/plugins/agy-codex-orbit/`, sets up an isolated `.venv`, writes `mcp_config.json`, and runs `--doctor` automatically. Reload plugins or restart Antigravity if **Codex Orbit** does not show up right away.

<details>
<summary>Run diagnostics manually (<code>--doctor</code>)</summary>

In the UI: click **⚙** in the topbar → **Run check**.

In a terminal:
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

## How It Works

Gemini hands the task to local Codex (`codex exec` / `codex exec resume`) and gets a short JSON summary when the turn ends. The Orbit panel reads live logs and quota and sends follow-ups without routing them through Gemini. The Gemini handoff and summary still use Gemini context; Codex runs use your Codex quota.

Live quota comes from your local Codex sign-in. If Orbit can't fetch it, the panel shows the last quota reading found in local logs.

```mermaid
flowchart TB
  G["Gemini (Antigravity)"]
  C["Local Codex CLI"]
  S["Local Logs & Quota"]
  P["Codex Orbit Panel"]

  G -->|"Task brief"| C
  C -->|"Compact JSON result"| G
  C -->|"Session logs"| S
  S -->|"Panel reads logs and quota"| P
  P -->|"Direct follow-up"| C
  P -.->|"Optional summary"| G
```

### What gets passed between Gemini and Codex?

Gemini sends the local Codex CLI a five-part brief: **Goal**, **Context & Contracts**, **Boundaries**, **Evidence**, and **Definition of Done**. Decisions that still matter can go into the context or become explicit constraints. The full Gemini chat is not sent.

At the end of the run, Orbit returns a short JSON result to Gemini. The side panel follows the local session logs separately. A follow-up can resume the same Codex session with just the new instructions.

<details>
<summary>Example: a read-only README review</summary>

In this Windows run, we ruled out installing or running the app before asking Gemini to delegate. The request to delegate didn’t repeat that decision, but Gemini included it under **Boundaries**.

![Handoff flow with a brief, a read-only Codex run, progress in the Orbit panel, and a JSON result](./assets/screenshots/orbit-handoff-flow.gif)

**Gemini → Codex** (actual brief; local path omitted)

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

**Orbit → Gemini** (selected fields; summary shortened)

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

## Features

### Live Panel & 52-Week Activity
- **Sidebar & Direct Follow-up**: Docked in both the left sidebar and right auxiliary pane, focusing active runs automatically. In the narrow side pane, the session list collapses into a drawer and a direct Codex follow-up input stays at the bottom.
- **Usage History**: Combines Antigravity-delegated runs and direct local Codex sessions into a 52-week heatmap (filterable by source and tokens/sessions, with a click through to each day's sessions), model breakdown, active streaks, and most-edited files.
- **Session View**: Collapsible prompts, reasoning summaries, Markdown output, collapsed command logs, and changed files you can click to open in Antigravity.

<p align="center">
  <img src="./assets/screenshots/sidepane-followup.png" width="380" alt="Codex Orbit side pane with direct follow-up input" />
</p>

### Model routing by remaining quota
Switch modes from the topbar or in chat. The bundled `codex-delegation` Skill guides Gemini on when to delegate. Both the **default** (`gpt-6.2-sol`) and **escalation** (`gpt-6.2-astra`) models can be changed in **⚙ Settings** from your local `~/.codex/models_cache.json`.

| Task Tier | `Eco` (`silent_low_cost`) | `Balanced` (`ask`, default) | `Max` (`silent_best`) |
| :--- | :--- | :--- | :--- |
| **Light** | Default model (`low`/`medium`) | Default model (`medium`) | Default model (`medium`) |
| **Standard** | Default model (`medium`) | Default model (`medium` review / `high` code) | Escalation model (`high`) * |
| **Complex** | Default model (`high`) | **Asks first with live 5h/7d quota** | Escalation model (`xhigh`) * |

*\* **Low-quota step-down** (default `< 15%` 5h remaining, configurable `5%–50%`): `Max` steps down to the default model while keeping the target reasoning effort; `Balanced` warns before escalating; the topbar quota badge turns amber/red.*

### Workspace Modes, Web Search & Process Control
- **Shared workspace (`workspace-write`, default)**: Codex edits directly in your active folder for sequential handoffs—no merge needed.
- **Read-only (`read-only`)**: Review diffs or audit code without modifying files.
- **Git worktree (`worktree`)**: Creates an isolated worktree per session under `${PLUGIN_DATA}/worktrees`, reuses it across resumed turns, and cleans up idle worktrees via **⚙ Settings → Prune idle worktrees** or `--prune-worktrees`.
- **Web search (`--web-search`)**: Runs Codex's native `--search` tool in Git or non-Git directories and writes cited Markdown reports.
- **Stop & handoff**: Terminate the child process tree of any managed run from the panel, or send a concise round/session summary back to Gemini when needed.

### Codex Desktop Sync
Orbit adds an `agy: ` prefix to delegated sessions and links them to the workspace project. In compatible Codex Desktop setups, you can open the session there and pick up where it left off.

---

## Example Prompts

Ask Gemini in Antigravity:

- **Backend + Frontend split**: *"Let Codex implement the `/api/webhooks` signature validator and pytest suite in this workspace, then wire up the settings form in the frontend."*
- **Read-only review**: *"Have Codex review my uncommitted changes in read-only mode for race conditions and missing error handling."*
- **Parallel worktree**: *"Delegate the parser refactor to Codex in an isolated git worktree while we keep working on the UI here."*
- **Web research**: *"Use Codex with web search to check the latest MCP Apps spec changes and write a cited summary to `research/mcp-apps.md`."*

---

## Configuration

Settings are saved in `${PLUGIN_DATA}/settings.json` and can be changed in **⚙ Settings** or via `delegate_cli.py`:

| CLI Flag | Default | Description |
| :--- | :--- | :--- |
| `--set-routing-mode` | `ask` | `silent_low_cost` (Eco), `ask` (Balanced), `silent_best` (Max) |
| `--set-default-model` | `gpt-6.2-sol` | Default model slug (`""` to reset) |
| `--set-escalation-model` | `gpt-6.2-astra` | Escalation model slug for complex/Max tasks (`""` to reset) |
| `--set-quota-guardrail` | `on` | `on` / `off` for 5h low-quota step-down |
| `--set-quota-threshold` | `15` | 5h remaining quota threshold percentage (`5`–`50`) |
| `--get-settings` / `--doctor` / `--prune-worktrees` | — | Print settings, run diagnostics, or remove idle worktrees |

### Environment Variables
- `CODEX_ORBIT_CODEX_BIN`: Path to `codex` / `codex.exe` if it is not on `PATH`.
- `CODEX_HOME`: Override Codex home directory (default: `~/.codex`).
- `CODEX_ORBIT_DATA_DIR`: Override plugin data directory.

---

## Troubleshooting

- **`codex_cli` check fails**: Make sure Codex CLI is installed and signed in (`codex`), or set `CODEX_ORBIT_CODEX_BIN`.
- **Quota shows a cached fallback**: Live quota uses `codex app-server`; when offline or signed out, Codex Orbit reads `rate_limits` from the latest local session log instead.
- **New project missing in Codex Desktop**: If Codex Desktop was already open during the first delegated run, restart it to refresh newly created projects.
- **Local checkout development**: Run `.\scripts\dev-link.ps1` (Windows) or `./scripts/dev-link.sh` (macOS/Linux). See [docs/DEVELOPMENT.md](./docs/DEVELOPMENT.md).

---

## Development & Testing

For UI builds (`ui/`), dev-linking (`dev-link.ps1` / `dev-link.sh`), and running tests (`pytest -v`), see [docs/DEVELOPMENT.md](./docs/DEVELOPMENT.md).

Hot-reload the MCP server from an Antigravity terminal:
- **Windows**: `.\scripts\refresh-mcp.ps1`
- **macOS / Linux**: `./scripts/refresh-mcp.sh`

## Roadmap

- Publish to PyPI for one-command setup with `uvx` or `pipx`.
- Review Git worktree diffs in the panel and merge, discard, or clean up with one click.
- Add per-task timeouts, step/budget limits, and live controls to stop or steer delegated tasks.
- Support pluggable adapters beyond Antigravity and Codex, including Claude Code and generic MCP clients.

## License

[MIT](./LICENSE)
