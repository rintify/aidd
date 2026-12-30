# Gemini CLI のツール対応表

スキルの操作に対応する Gemini CLI のツールは以下のとおり。

| 操作 | Gemini CLI の機能 |
|---|---|
| ファイルを読む | `read_file` |
| 複数ファイルを一度に読む | `read_many_files` |
| 新規作成 | `write_file` |
| 編集 | `replace` |
| シェルコマンド実行 | `run_shell_command` |
| 内容を検索 | `grep_search` |
| 名前で検索 | `glob` |
| ディレクトリ内の一覧 | `list_directory` |
| URL の取得 | `web_fetch` |
| ウェブ検索 | `google_web_search` |
| スキルの起動 | `activate_skill` |
| 別の担当に依頼（汎用の雛形） | `invoke_agent` で `agent_name: "generalist"`。チャットでは `@generalist` も使える（[詳細](#別の担当に依頼する機能)） |
| タスク追跡（作成、完了） | 利用可能なら `write_todos`。状態は pending、in_progress、completed、cancelled、blocked |

## 指示ファイル

「指示ファイル」は `GEMINI.md` を指す。全体の `~/.gemini/GEMINI.md`、作業場所と親ディレクトリのプロジェクト設定、ツールがファイルを参照した下位ディレクトリの GEMINI.md を階層的に読む。

## 個人用スキルの場所

個人用は `~/.gemini/skills/` に置く。Codex、Copilot CLI と共有できる `~/.agents/skills/` も使える。同じ範囲に両方あれば `.agents/skills/` が優先される。スキルごとにサブディレクトリを設け、先頭に `name` と `description` の設定を持つ SKILL.md を置く。

## 別の担当に依頼する機能

`invoke_agent` に `agent_name` と `prompt` を渡す。チャットの `@generalist <prompt>` は `agent_name: "generalist"` で呼ぶのと同じ。組み込みには `generalist`、`cli_help`、`codebase_investigator`、ブラウザー有効時の `browser_agent` がある。

汎用の担当に依頼する場合は雛形ファイルを使うか、直接依頼文を渡す。

| 指示 | 呼び方 |
|---|---|
| `*-prompt.md` などを参照する | 雛形を埋め、`invoke_agent` に `agent_name: "generalist"` と完成した依頼文を渡す |
| requesting-code-review の `code-reviewer.md` を参照する | 同じ指定で、記入したレビュー依頼を渡す |
| 直接依頼文が書いてある | 同じ指定で、その依頼文を渡す |

### 雛形の記入

`{WHAT_WAS_IMPLEMENTED}` や `[FULL TEXT of task]` などをすべて置き換えてから全文を `invoke_agent` に渡す。役割、評価基準、出力形式は雛形にあり、担当がそれに従う。

### 並列実行

Gemini CLI は同じ応答内の複数の `invoke_agent` や一つの依頼内の複数の `@generalist` に対応する。依存のある作業は順に進める。AIDD では実装を並列委任しない。

## Gemini CLI 独自の追加ツール

| ツール | 用途 |
|---|---|
| `get_internal_docs` | 同梱文書を参照 |
| `ask_user` | 文章、単一選択、複数選択の質問 |
| `enter_plan_mode`、`exit_plan_mode` | 読み取り専用の計画モードに入る、出る |
| `update_topic` | 現在の会話の主題や戦略的な意図を更新 |
| `complete_task` | 担当の完了を通知して結果を親へ返す |
| `tracker_create_task`、`tracker_update_task`、`tracker_get_task`、`tracker_list_tasks`、`tracker_add_dependency`、`tracker_visualize` | 依存関係と可視化を備えたタスク管理 |
| `read_mcp_resource`、`list_mcp_resources` | MCP リソースにアクセス |
