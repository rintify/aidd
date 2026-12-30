# Antigravity CLI（agy）のツール対応表

スキルの指示は操作単位で書かれている。Antigravity CLI（`agy`）では次を使う。

| 操作 | Antigravity CLI の機能 |
|---|---|
| 別の担当に依頼（汎用の雛形） | `invoke_subagent` で組み込みの `TypeName` を指定する。全機能は `self`、読み取り専用は `research` |
| タスク追跡（作成、完了） | `write_to_file` に `IsArtifact: true` と `ArtifactType: "task"` を指定し、タスク用の成果物を使う。`manage_task` はバックグラウンド処理の管理用 |

## タスク追跡

専用の ToDo ツールはない。`manage_task` の `list`、`kill`、`status`、`send_input` はバックグラウンド処理向けで、確認表ではない。タスクの作成や追跡には Markdown のチェックリストを `write_to_file`（`IsArtifact: true`、`ArtifactMetadata.ArtifactType: "task"`）で保存し、`replace_file_content` または `multi_replace_file_content` で更新する。

複数の工程にまたがる作業の開始時に、計画の全手順を載せたタスク用の成果物を作る。各手順を終えたら `- [x]` を付ける。計画が変われば一覧を更新する。残作業の判断基準になるので常に最新にし、会話が長くなったら各手順の前に読み直す。
