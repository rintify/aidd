# Muse のツール対応表

スキルの操作に対応する Muse のツールは以下のとおり。

| 操作 | Muse の機能 |
|---|---|
| ファイルを読む | `read_file` |
| 複数ファイルを読む | `read_file` を複数回または `search` |
| 新規作成 | `write_file` |
| 編集 | `edit_file` |
| シェルコマンド実行 | `bash` |
| 内容を検索 | `search` |
| ファイル名で検索 | `search` に `glob` を付ける |
| URL の取得 | `web_fetch` |
| ウェブ検索 | `web_search` |
| スキルの起動 | `skills/<name>/SKILL.md` を `read_file` で読むか `read_skill` |
| 別の担当に依頼（汎用の雛形） | 依頼文を埋めて `subagent_spawn` |
| タスク追跡（作成、完了） | `write_todos` または `bash` でタスクファイルを扱う |
| 本人への質問 | `request_user_input` |

## 指示ファイル

プロジェクトルートの `CLAUDE.md` または `AGENTS.md`。設定されていれば階層的に読み込む。

## スキルの起動

`read_skill` に一覧の ID またはパスを渡すか、SKILL.md を直接読む。上流プラグインが `SessionStart` のフックで `using-superpowers` を既に読み込んでいる場合は再読不要。

## 別の担当に依頼する

`subagent_spawn` を使って分離された担当に依頼する。担当者やレビュアー向けの依頼文は先に雛形を埋める。機能がなければ架空の呼び出しを作らず同じセッションで進める。

## タスク追跡

`write_todos` を使い、スキルの各チェック項目に一つずつタスクを作る。進行に応じて in_progress、completed に更新する。利用できない場合は `write_file` と `edit_file` で Markdown のタスクファイルを管理する。
