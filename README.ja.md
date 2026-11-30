<div align="center">
  <img src="./assets/logo.svg" alt="Codex Orbit logo" width="64" height="64" />
  <h1>Codex Orbit</h1>
  <p>
    <strong>Antigravity のタスクをローカルの Codex に任せ、進捗をサイドパネルで確認できます。</strong>
  </p>
  <p>
    <a href="./README.md">English</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-TW.md">繁體中文</a> · <strong>日本語</strong>
  </p>
  <p>
    <a href="#仕組み"><img src="https://img.shields.io/badge/Antigravity-2.0%20MCP%20App-2563eb?style=flat-square" height="20" alt="Antigravity 2.0 MCP App" /></a> <a href="#クイックスタート"><img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-475569?style=flat-square" height="20" alt="Windows | macOS | Linux" /></a> <a href="#主な機能"><img src="https://img.shields.io/badge/Version-0.1.0-0ea5e9?style=flat-square" height="20" alt="Version 0.1.0" /></a> <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-16a34a?style=flat-square" height="20" alt="MIT License" /></a> <a href="https://github.com/LIU423/agy-codex-orbit/actions/workflows/ci.yml"><img src="https://github.com/LIU423/agy-codex-orbit/actions/workflows/ci.yml/badge.svg?branch=main" height="20" alt="CI" /></a>
  </p>
</div>

**Codex Orbit** は、Google Antigravity 2.0 向けの MCP App プラグインです。Gemini からローカルの **OpenAI Codex CLI** へ実装・デバッグ・コードレビュー・Web 調査を委任でき、サイドパネル上でログの確認、5h/7d クォータ残量のチェック、Codex に直接追加指示を送れます。

![Codex Orbit デモ](./assets/screenshots/codex-orbit-demo.gif)

---

## クイックスタート

### 前提条件
- **Google Antigravity 2.0**
- Git
- サインイン済みの **Codex CLI** 実行ファイル。単体でインストールした CLI のほか、Orbit が見つけられる場合は Codex Desktop や VS Code 拡張機能に同梱された実行ファイルも使えます。
- **Python 3.11 以上** *（Node.js は不要です）*

### Antigravity からインストール

Antigravity のチャットに次の文を貼り付けてください。

```text
https://github.com/LIU423/agy-codex-orbit の Quick Start に従って、このパソコンに Codex Orbit v0.1.0 をインストールし、動作を確認してください。手順はそのまま実行し、私の操作が必要なときだけ教えてください。
```

### 手動でインストール

**Windows (PowerShell):**
```powershell
git clone --branch v0.1.0 https://github.com/LIU423/agy-codex-orbit.git
cd agy-codex-orbit
.\scripts\install.ps1
```
> `python` が `PATH` にない場合は `-PythonBin C:\Path\To\python.exe` を指定してください。

**macOS / Linux:**
```bash
git clone --branch v0.1.0 https://github.com/LIU423/agy-codex-orbit.git
cd agy-codex-orbit
./scripts/install.sh
```
> 特定の Python を使う場合は `PYTHON_BIN=/path/to/python3 ./scripts/install.sh` を実行してください。

インストーラーは `~/.gemini/config/plugins/agy-codex-orbit/` へプラグインをコピーし、専用の `.venv` 作成・`mcp_config.json` の生成・`--doctor` による環境診断まで自動で行います。**Codex Orbit** がすぐ表示されない場合は、プラグインを再読み込みするか Antigravity を再起動してください。

<details>
<summary>手動で環境診断を実行する（<code>--doctor</code>）</summary>

UI から：ヘッダーの **⚙** → **診断を実行**。

ターミナルから：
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

## 仕組み

Gemini がローカルの Codex（`codex exec` / `codex exec resume`）にタスクを渡すと、完了時に短い JSON の要約が返ります。進捗ログと利用枠の確認、Codex への追加指示は、Gemini を介さずに Orbit のパネルで行えます。委任と要約は Gemini のコンテキストを使い、タスクの実行には Codex の利用枠を使います。

利用枠の残りはローカルでサインイン済みの Codex から取得します。取得できない場合は、ローカルログにある直近の値を表示します。

```mermaid
flowchart TB
  G["Gemini (Antigravity)"]
  C["ローカル Codex CLI"]
  S["ローカルログ ＆ 残量"]
  P["Codex Orbit パネル"]

  G -->|"タスク指示"| C
  C -->|"短い JSON 結果"| G
  C -->|"セッションログ"| S
  S -->|"パネルでログと利用枠を取得"| P
  P -->|"追加指示"| C
  P -.->|"任意で要約を共有"| G
```

### Gemini と Codex の間で何が渡る？

Gemini はローカルの Codex CLI に、**目的**、**背景と取り決め**、**作業範囲の制約**、**根拠**、**完了条件**の 5 項目をまとめた作業指示を送ります。作業に関わる過去の判断は、背景や制約として織り込めます。Gemini との会話全体は送りません。

実行が終わると、Orbit は短い JSON を Gemini に返します。サイドパネルはそれとは別に、ローカルのセッションログを読み取ります。続きは同じ Codex セッションで再開できるため、新しい指示だけを送れば済みます。

<details>
<summary>例：読み取り専用で README をレビューする</summary>

この Windows での実行では、アプリをインストールも起動もしないと決めてから、Gemini に作業を委譲しました。その依頼では制約を繰り返しませんでしたが、Gemini は作業指示の **Boundaries** に明記しました。

![引き継ぎの流れ：作業指示、読み取り専用の実行、サイドパネルでの進捗確認、JSON の返却](./assets/screenshots/orbit-handoff-flow.gif)

**Gemini → Codex**（実際の作業指示。ローカルパスは省略）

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

**Orbit → Gemini**（実際の応答から一部の項目を抜粋。要約は短縮）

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

## 主な機能

### ライブパネル ＆ 52 週間アクティビティ
- **サイドパネルでの確認と追加指示**：左サイドバーと右補助ペインの両方に対応し、実行中のタスクへ自動でフォーカスします。狭い右ペインではセッション一覧がドロワーに収まり、下部に Codex 直接入力欄が固定されます。
- **利用履歴の集計**：AGY 経由の委任タスクと直接実行した Codex セッションをまとめて集計し、52 週間ヒートマップ（ソース別・トークン／セッション数切替、日付絞り込み）、モデル内訳、連続稼働日数、編集頻度の高いファイルを表示します。
- **セッション表示**：プロンプトや思考メモの折りたたみ、Markdown レンダリング、コマンド出力の折りたたみ、クリックして Antigravity で開ける変更ファイルの一覧を備えています。

<p align="center">
  <img src="./assets/screenshots/sidepane-followup.png" width="380" alt="Codex Orbit の右サイドパネルと追加指示の入力欄" />
</p>

### クォータ連動モデルルーティング
同梱の `codex-delegation` Skill は、どのタスクを委任するかの判断に使われます。モードはヘッダーまたはチャットから切り替えられます。**標準モデル**（`gpt-6.2-sol`）と**上位モデル**（`gpt-6.2-astra`）は、**⚙ 設定** からローカルの `~/.codex/models_cache.json` にあるモデルへ変更可能です。

| タスク難易度 | `Eco` (`silent_low_cost`) | `Balanced` (`ask`・初期値) | `Max` (`silent_best`) |
| :--- | :--- | :--- | :--- |
| **軽量** | 標準モデル (`low`/`medium`) | 標準モデル (`medium`) | 標準モデル (`medium`) |
| **標準** | 標準モデル (`medium`) | 標準モデル (レビュー `medium` / 実装 `high`) | 上位モデル (`high`) * |
| **複雑** | 標準モデル (`high`) | **5h/7d 残量を表示してユーザー確認** | 上位モデル (`xhigh`) * |

*\* **低残量時の自動切替**（初期値 5h 残量 `< 15%`、`5%–50%` で変更可）：`Max` では推論強度を維持したまま標準モデルへ自動で切り替え、`Balanced` では昇格前に注意を表示します。ヘッダーの残量バッジも警告色になります。*

### ワークスペースモード、Web 検索 ＆ プロセス制御
- **同一ディレクトリ（`workspace-write`・初期値）**：現在のワークスペースを直接編集します。順番に作業を引き継ぐ場合、マージ作業が不要です。
- **読み取り専用（`read-only`）**：ファイルを一切変更せずに差分レビューや調査を実行します。
- **Git worktree（`worktree`）**：`${PLUGIN_DATA}/worktrees` にセッションごとの隔離ディレクトリを作成し、`resume` でも再利用します。待機中の worktree は **⚙ 設定 → 待機中 Worktree を削除** または `--prune-worktrees` で整理できます。
- **Web 検索（`--web-search`）**：Codex 標準の `--search` を使い、Git 管理外のフォルダでも調査して出典付き Markdown レポートを書き出せます。
- **停止と要約の共有**：管理下の実行プロセスツリーをパネルから停止でき、必要なときだけ簡潔なセッション／ラウンド要約を Gemini へ返せます。

### Codex Desktop 連携
Orbit は委任したセッションのタイトルに `agy: ` を付け、作業先のプロジェクトにひも付けます。対応する Codex Desktop 環境では、そのセッションを開いて作業を続けられます。

---

## プロンプト例

Antigravity のチャットから自然な日本語で依頼できます：

- **バックエンド・フロントエンド分業**：*「このワークスペースで `/api/webhooks` の署名検証と pytest を Codex に実装させ、完了後にフロントエンドのフォームを接続して。」*
- **読み取り専用レビュー**：*「未コミットの変更を Codex に read-only モードでレビューさせ、競合状態や例外処理の漏れを確認して。」*
- **並列 worktree**：*「パーサーのリファクタリングは分離した git worktree で Codex に任せ、こちらでは UI を進めよう。」*
- **Web 調査**：*「Codex の Web 検索で最新の MCP Apps 仕様変更を調べ、出典付きのまとめを `research/mcp-apps.md` に書いて。」*

---

## 設定

設定は `${PLUGIN_DATA}/settings.json` に保存され、**⚙ 設定** または `delegate_cli.py` から変更できます：

| CLI フラグ | 初期値 | 内容 |
| :--- | :--- | :--- |
| `--set-routing-mode` | `ask` | `silent_low_cost` (`Eco`)、`ask` (`Balanced`)、`silent_best` (`Max`) |
| `--set-default-model` | `gpt-6.2-sol` | 標準モデルのスラッグ（`""` でリセット） |
| `--set-escalation-model` | `gpt-6.2-astra` | 複雑タスク／`Max` 用の上位モデル（`""` でリセット） |
| `--set-quota-guardrail` | `on` | `on` / `off`（5h 低残量時の自動切替） |
| `--set-quota-threshold` | `15` | 自動切替の 5h 残量しきい値（`5`–`50`%） |
| `--get-settings` / `--doctor` / `--prune-worktrees` | — | 設定表示、環境診断、待機中 worktree の削除 |

### 環境変数
- `CODEX_ORBIT_CODEX_BIN`：`codex` が `PATH` にない場合に実行ファイルパスを明示指定。
- `CODEX_HOME`：Codex 設定ディレクトリの上書き（既定：`~/.codex`）。
- `CODEX_ORBIT_DATA_DIR`：プラグインデータディレクトリの上書き。

---

## トラブルシューティング

- **`codex_cli` チェックが失敗する**：Codex CLI がインストール・サインイン済みか確認するか、`CODEX_ORBIT_CODEX_BIN` を設定してください。
- **クォータがキャッシュ表示になる**：ライブ取得には `codex app-server` を使用します。オフラインや未ログイン時は、最新のローカルセッションログに含まれる `rate_limits` を表示します。
- **Codex Desktop に新規プロジェクトが表示されない**：初回委任時に Codex Desktop が起動していた場合は、再起動すると一覧に反映されます。
- **ローカルソースでの開発**：`.\scripts\dev-link.ps1`（Windows）または `./scripts/dev-link.sh`（macOS/Linux）を使用してください。詳細は [docs/DEVELOPMENT.md](./docs/DEVELOPMENT.md) を参照してください。

---

## 開発とテスト

UI ビルド（`ui/`）、開発用リンク（`dev-link.ps1` / `dev-link.sh`）、テスト実行（`pytest -v`）については [docs/DEVELOPMENT.md](./docs/DEVELOPMENT.md) をご覧ください。

Antigravity ターミナルから MCP サーバーを再読み込みするには：
- **Windows**：`.\scripts\refresh-mcp.ps1`
- **macOS / Linux**：`./scripts/refresh-mcp.sh`

## ロードマップ

- PyPI で公開し、`uvx` や `pipx` でワンコマンドインストールに対応する。
- パネル上で Git worktree の差分を確認し、マージ・破棄・削除をワンクリックで行えるようにする。
- 委任タスクごとのタイムアウト・ステップ数・予算上限と、実行中の中止・軌道修正コントロールを追加する。
- Antigravity / Codex 以外にも、Claude Code や汎用 MCP クライアント向けの差し替え可能なアダプターに対応する。

## ライセンス

[MIT](./LICENSE)
