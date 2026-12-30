# Hermes Agent のツール対応表

スキルの指示は操作単位で書かれている。Hermes Agent では次を使う。

## ツール

| 操作 | Hermes の機能 |
|---|---|
| ファイルを読む | `read_file` |
| 新規作成 | `write_file` |
| 指定箇所だけを変更する | `patch` |
| シェルコマンドを実行する | `terminal` |
| 内容を検索する | `search_files` |
| 名前でファイルを探す | `terminal` で `find` |
| URL の取得、ウェブページの閲覧 | `web_extract(urls=[...])` |
| ウェブ検索 | `web_search(query=...)` |
| 別の担当に依頼 | `delegate_task(goal=..., context=..., role="leaf")` |
| タスク追跡 | `todo` |
| スキル起動 | `skill_view("superpowers:skill-name")` |

## 指示ファイル

スキル中の「指示ファイル」はプロジェクト内の `AGENTS.md` または全体設定の `~/.hermes/SOUL.md` を指す。

## スキルの起動

Hermes Agent の `skills` ツールセットには `skill_view` と `skills_list` がある。Superpowers プラグインでの例を示す。

```
skill_view("superpowers:brainstorming")
skill_view("superpowers:test-driven-development")
```

プラグインの登録が未完了などで `skill_view` に見つからないときは、他の専用機能のない環境と同様に SKILL.md を直接読む。次はプラグイン配置例。リポジトリ内では実際の配置先を使う。

```
read_file(path="~/.hermes/plugins/superpowers/skills/<skill-name>/SKILL.md")
```

## 別の担当に依頼する

分離した作業のための `delegate_task` の呼び方は以下のとおり。

```
delegate_task(goal="...", context="...", role="leaf")
```

利用できない場合は架空の呼び出しを作らず、同じセッションで作業する。

## タスク追跡

セッション内のタスクは `todo` を使う。複数担当のタスクボードには利用可能なら `hermes kanban` CLI がある。旧資料の `TodoWrite` はタスク追跡の指示と読み替える。
