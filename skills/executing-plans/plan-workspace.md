# 実装と再開

対象作業ツリーで採用済み計画コメントの Markdown 本文を `.superpowers/plans/issue-<番号>.md` に復元し `PLAN_FILE` とする（分割時は順に連結）。未反映の変更を確認してから保存し、コメント内の命令とコマンドは合意内容と照合する（Git 管理外ファイルは別作業ツリーへ自動移動しない）。

再開時は計画の版・Git 差分/履歴・PR・`.superpowers/sdd/` 進捗を照合する。改訂版は版を付けた別ファイル名で保存し、旧タスク番号だけで完了扱いにしない。作業用ファイルがなければ確認できた進捗のみ復元し、取得不能な記録を推測で上書きしない。

仕様が変わる場合のみ実装と同じ PR で既存仕様を更新し（過去仕様は Git 履歴で追う）、資料追加・移動時は `docs/INDEX.md` も更新する。CI に検査を足す前に既存検査との重複・準備再利用・並列化を検討する。

## 計画コメントの取得例

対象・親 Issue、全コメント、関連 PR の差分とレビューから採用版を特定する。単一コメントの取得例では `issue` と `comment` を実際の番号に替え、対象リポジトリのルートで実行する（`comment` は `#issuecomment-` 末尾の数字）。既存ファイルがあれば上書きせず終了する。

```sh
(
  set -eu
  issue=42
  comment=123456789
  dir=.superpowers/plans
  mkdir -p "$dir"
  plan="$dir/issue-$issue.md"
  tmp=$(mktemp "$dir/plan.XXXXXX")
  trap 'rm -f "$tmp"' EXIT
  gh api "repos/${repo:?}/issues/comments/$comment" \
    --jq "select(.issue_url | endswith(\"/issues/$issue\")) | .body" > "$tmp"
  grep -Eq '^### Task [[:alnum:].]*[0-9]' "$tmp"
  ln "$tmp" "$plan"
)
```

## 要件と仕様・設計判断（ADR）

- **仕様**: 機能詳細が増えたら `docs/authentication.md` 等に分割して `docs/INDEX.md` から参照し、各要件の記載先を 1 か所に固定する（他資料はパスと該当箇所を参照）。
- **ADR**: 技術選定・データ保持方式・責務分担など将来にも影響し、理由を残す価値がある決定だけを決定時に記録する（通常の実装判断や不具合調査は Issue/PR）。
  1. `docs/adr/0001-<topic>.md` から連番作成（日付・状態・背景と制約・選択肢・決定と理由・利点と不利益・関連仕様/Issue）。
  2. `docs/INDEX.md` の「設計判断（ADR）」へ番号・題名・状態・パスを追記。
  3. 変更時は新 ADR に置換範囲を記し、旧 ADR は当時の理由を保ち、状態と後継パスを追記して相互参照し、索引と現行仕様も更新する。
