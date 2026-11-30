<div align="center">
  <img src="./assets/logo.svg" alt="Codex Orbit logo" width="64" height="64" />
  <h1>Codex Orbit</h1>
  <p>
    <strong>把 Antigravity 裡的任務交給本機 Codex，在側邊面板查看即時進度。</strong>
  </p>
  <p>
    <a href="./README.md">English</a> · <a href="./README.zh-CN.md">简体中文</a> · <strong>繁體中文</strong> · <a href="./README.ja.md">日本語</a>
  </p>
  <p>
    <a href="#運作方式"><img src="https://img.shields.io/badge/Antigravity-2.0%20MCP%20App-2563eb?style=flat-square" height="20" alt="Antigravity 2.0 MCP App" /></a> <a href="#快速開始"><img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-475569?style=flat-square" height="20" alt="Windows | macOS | Linux" /></a> <a href="#主要功能"><img src="https://img.shields.io/badge/Version-0.1.0-0ea5e9?style=flat-square" height="20" alt="Version 0.1.0" /></a> <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-16a34a?style=flat-square" height="20" alt="MIT License" /></a> <a href="https://github.com/LIU423/agy-codex-orbit/actions/workflows/ci.yml"><img src="https://github.com/LIU423/agy-codex-orbit/actions/workflows/ci.yml/badge.svg?branch=main" height="20" alt="CI" /></a>
  </p>
</div>

**Codex Orbit** 是 Google Antigravity 2.0 的 MCP App 外掛。它讓 Gemini 將編碼、除錯、程式碼審查與網路搜尋任務委派給本機 **OpenAI Codex CLI** 執行，同時提供側邊面板來追蹤輸出、查看 5h/7d 額度，並直接向 Codex 追加指令。

![Codex Orbit 示範](./assets/screenshots/codex-orbit-demo.gif)

---

## 快速開始

### 前置需求
- **Google Antigravity 2.0**
- Git
- 本機有可執行的 **Codex CLI**，且已登入。可使用獨立安裝的 CLI，也可使用 Codex Desktop 或 VS Code 擴充功能內附的執行檔，前提是 Orbit 找得到它。
- **Python 3.11+** *（無需安裝 Node.js）*

### 用 Antigravity 安裝

把這段提示詞貼到 Antigravity 對話中：

```text
請依照 https://github.com/LIU423/agy-codex-orbit 的 Quick Start，在這台電腦上安裝並檢查 Codex Orbit v0.1.0。請直接執行，只有需要我操作時再告訴我。
```

### 手動安裝

**Windows (PowerShell)：**
```powershell
git clone --branch v0.1.0 https://github.com/LIU423/agy-codex-orbit.git
cd agy-codex-orbit
.\scripts\install.ps1
```
> 若 `python` 不在 `PATH` 中，可傳入 `-PythonBin C:\Path\To\python.exe`。

**macOS / Linux：**
```bash
git clone --branch v0.1.0 https://github.com/LIU423/agy-codex-orbit.git
cd agy-codex-orbit
./scripts/install.sh
```
> 如需指定 Python 路徑，請執行 `PYTHON_BIN=/path/to/python3 ./scripts/install.sh`。

安裝腳本會將外掛複製到 `~/.gemini/config/plugins/agy-codex-orbit/`，建立獨立 `.venv`、產生 `mcp_config.json`，並自動執行 `--doctor` 環境檢查。若 **Codex Orbit** 未立即顯示，在 Antigravity 中重新載入外掛或重啟用戶端即可。

<details>
<summary>手動執行環境檢查（<code>--doctor</code>）</summary>

在介面中：點擊頂欄 **⚙** → **執行自檢**。

在終端機中：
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

## 運作方式

Gemini 把任務交給本機 Codex（`codex exec` / `codex exec resume`），回合結束時收到一段簡短的 JSON 摘要。即時記錄、額度查詢和追加指令都在 Orbit 面板上處理，不經過 Gemini。委派和摘要仍會占用 Gemini 的上下文，實際執行則使用 Codex 的額度。

即時額度來自本機的 Codex 登入。無法取得時，面板會顯示本機記錄中最近一次的額度。

```mermaid
flowchart TB
  G["Gemini (Antigravity)"]
  C["本機 Codex CLI"]
  S["本機紀錄與額度"]
  P["Codex Orbit 面板"]

  G -->|"任務簡報"| C
  C -->|"精簡 JSON 結果"| G
  C -->|"寫入工作階段紀錄"| S
  S -->|"面板讀取記錄與額度"| P
  P -->|"直接追問"| C
  P -.->|"依需求回傳摘要"| G
```

### Gemini 和 Codex 之間會傳送哪些資訊？

Gemini 會為本機的 Codex CLI 寫一份五段式任務簡報：**目標**、**背景與約定**、**限制**、**證據**和**驗收標準**。仍會影響任務的決定，可以寫入背景，也可以列成明確限制。不會把 Gemini 的整段對話傳過去。

執行結束後，Orbit 會把簡短的 JSON 結果交回 Gemini。側邊面板另外讀取本機工作階段的記錄。後續可以在同一個 Codex 工作階段接著做，只傳送新的指示。

<details>
<summary>範例：以唯讀方式檢查 README</summary>

這次在 Windows 上實測時，我們先排除了安裝或執行應用程式，再請 Gemini 委派任務。委派時沒有重提這個決定，但 Gemini 把它寫進了簡報的 **Boundaries**。

![交接流程：傳送簡報、唯讀執行、在側邊面板查看進度、回傳 JSON](./assets/screenshots/orbit-handoff-flow.gif)

**Gemini → Codex**（實測簡報，已隱去本機路徑）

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

**Orbit → Gemini**（實測回傳欄位摘錄，摘要已縮短）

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

### 即時面板與 52 週統計
- **側欄檢視與直接追問**：支援左側欄與右側輔助欄，執行中的任務會自動聚焦。窄幅右側欄會將清單收合至抽屜，並在底部固定顯示 Codex 追加指令的輸入欄。
- **用量與熱力圖**：整合顯示 Antigravity 委派的任務與直接執行的本機 Codex 工作階段，提供 52 週日曆熱力圖（可依來源與 Token／工作階段數篩選，點選日期查看當天的工作階段）、模型分佈、連續活躍天數與經常變更的檔案。
- **工作階段檢視**：支援收合 Prompt 與思考摘要、Markdown 渲染、預設收合指令輸出，點擊變更檔案標籤即可直接在 Antigravity 開啟。

<p align="center">
  <img src="./assets/screenshots/sidepane-followup.png" width="380" alt="Codex Orbit 側邊欄與底部追加指令的輸入欄" />
</p>

### 依剩餘額度切換模型
內附的 `codex-delegation` Skill 提供 Gemini 委派任務的規則。可在頂欄或對話中切換模式。**預設模型**（`gpt-6.2-sol`）與**升級模型**（`gpt-6.2-astra`）皆可在 **⚙ 設定** 中從 `~/.codex/models_cache.json` 調整。

| 任務難度 | 節能 (`silent_low_cost`) | 均衡 (`ask`，預設) | 極致 (`silent_best`) |
| :--- | :--- | :--- | :--- |
| **輕量** | 預設模型 (`low`/`medium`) | 預設模型 (`medium`) | 預設模型 (`medium`) |
| **一般** | 預設模型 (`medium`) | 預設模型 (`medium` 審查 / `high` 開發) | 升級模型 (`high`) * |
| **複雜** | 預設模型 (`high`) | **顯示即時 5h/7d 額度並請使用者確認** | 升級模型 (`xhigh`) * |

*\* **低額度自動降級**（預設 5h 剩餘 `< 15%` 觸發，可調 `5%–50%`）：`極致` 模式自動切回預設模型但保留目標推理強度；`均衡` 模式在升級確認時附帶提醒；頂欄額度徽章轉為琥珀色或紅色。*

### 工作區模式、網路搜尋與程序控制
- **同目錄協作（`workspace-write`，預設）**：Codex 直接修改目前工作區檔案，適合循序交接，無需手動合併。
- **唯讀審查（`read-only`）**：排查問題或審查未提交變更，不修改任何檔案。
- **Git worktree（`worktree`）**：在 `${PLUGIN_DATA}/worktrees` 為每個工作階段建立隔離目錄，多輪 `resume` 自動沿用；閒置目錄可透過 **⚙ 設定 → 清理閒置 Worktree** 或 `--prune-worktrees` 清理。
- **網路搜尋（`--web-search`）**：使用 Codex 原生 `--search` 工具，在 Git 或非 Git 目錄都能即時搜尋並寫出附來源引用的 Markdown 報告。
- **中止與摘要回傳**：可從面板一鍵終止受管任務的程序樹，或在需要時將精簡回合／工作階段摘要回傳給 Gemini。

### Codex Desktop 同步
Orbit 會在委派的工作階段標題加上 `agy: `，並連結到對應的工作區專案。在相容的 Codex Desktop 環境中，可以開啟該工作階段並接著做。

---

## 對話範例

在 Antigravity 中直接以自然語言派發任務即可：

- **前後端分工**：*「讓 Codex 在目前工作區完成 `/api/webhooks` 驗簽邏輯與 pytest 單元測試，完成後由你接上前端表單。」*
- **唯讀審查**：*「讓 Codex 以唯讀模式審查目前未提交的變更，重點檢查競態與例外處理。」*
- **並行 worktree**：*「把解析器重構放到隔離 git worktree 讓 Codex 處理，我們這邊繼續改前端。」*
- **網路搜尋**：*「讓 Codex 開啟網路搜尋查一下最新 MCP Apps 規範變動，把附來源引用的整理寫到 `research/mcp-apps.md`。」*

---

## 設定

設定儲存於 `${PLUGIN_DATA}/settings.json`，可在 **⚙ 設定** 或透過 `delegate_cli.py` 修改：

| CLI 參數 | 預設值 | 說明 |
| :--- | :--- | :--- |
| `--set-routing-mode` | `ask` | `silent_low_cost`（節能）、`ask`（均衡）、`silent_best`（極致） |
| `--set-default-model` | `gpt-6.2-sol` | 預設模型（傳入 `""` 恢復預設） |
| `--set-escalation-model` | `gpt-6.2-astra` | 複雜／極致模式升級模型（傳入 `""` 恢復預設） |
| `--set-quota-guardrail` | `on` | `on` / `off`，開關 5h 低額度降級 |
| `--set-quota-threshold` | `15` | 5h 剩餘額度觸發門檻百分比（`5`–`50`） |
| `--get-settings` / `--doctor` / `--prune-worktrees` | — | 檢視設定、執行環境檢查、清理閒置 worktree |

### 環境變數
- `CODEX_ORBIT_CODEX_BIN`：`codex` 不在 `PATH` 中時明確指定執行檔路徑。
- `CODEX_HOME`：覆寫 Codex 設定目錄（預設 `~/.codex`）。
- `CODEX_ORBIT_DATA_DIR`：覆寫外掛資料目錄。

---

## 常見問題

- **`codex_cli` 檢查失敗**：確認本機已安裝並登入 Codex CLI（`codex`），或設定 `CODEX_ORBIT_CODEX_BIN`。
- **額度顯示來自本機快取**：即時額度優先透過 `codex app-server` 取得；離線或未登入時會自動讀取最近一筆本機工作階段紀錄中的 `rate_limits`。
- **Codex Desktop 中看不到新建專案**：若首次委派時 Codex Desktop 已開啟，重啟用戶端重新整理即可。
- **在本機開發外掛**：執行 `.\scripts\dev-link.ps1`（Windows）或 `./scripts/dev-link.sh`（macOS/Linux），詳見 [docs/DEVELOPMENT.md](./docs/DEVELOPMENT.md)。

---

## 開發與測試

UI 建置（`ui/`）、開發模式連結（`dev-link.ps1` / `dev-link.sh`）與測試說明（`pytest -v`）請見 [docs/DEVELOPMENT.md](./docs/DEVELOPMENT.md)。

在 Antigravity 終端機中重新載入 MCP 伺服器：
- **Windows**：`.\scripts\refresh-mcp.ps1`
- **macOS / Linux**：`./scripts/refresh-mcp.sh`

## 路線圖

- 發布至 PyPI，支援透過 `uvx` 或 `pipx` 單一指令安裝。
- 在面板中檢視 Git worktree 差異，並支援一鍵合併、捨棄或清理。
- 為每個委派任務加入逾時、步驟數與預算上限，支援執行中中止或調整方向。
- 加入可插拔的 Agent 介接器，支援 Antigravity 與 Codex 之外的工具（例如 Claude Code 與通用 MCP 用戶端）。

## 授權條款

[MIT](./LICENSE)
