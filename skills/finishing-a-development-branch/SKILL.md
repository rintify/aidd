---
name: finishing-a-development-branch
description: 実装済み作業ブランチをドラフト PR として提出し、レビュー・統合・後片付けを進めるときに使う。
---

# 開発ブランチの作業を終える

**流れ**: 検証 → ドラフト PR → CI と独立レビュー → 必要な人の確認 → Squash マージ → 後片付け。指定地点で止め、再開時は同じ PR を使う。

## 未コミットファイルの保護

worktree 内の未コミット変更・未追跡ファイル・`.superpowers/` 残存領域は復旧不能として扱い、手段を問わず勝手に消さない。例えば `rm`・`git clean`・`git stash`・`git checkout`・`git restore`・`git worktree remove --force` を削除目的で使わない。「片付けて」「worktree/ブランチを消して」の指示にこれらは含まれない。本人が個別指定した範囲のみ対象とし、対話不能・無回答なら**保持**し、他の作業を終えて最終報告に一覧と質問を残す。

## 手順 1　テストを確認する

プロジェクト全体のテスト（`npm test`、`cargo test`、`pytest`、`go test ./...` 等）を実行する。失敗時は件数と内容を報告して停止する。

成功したら同じディレクトリの `github.md` に従って提出から統合まで進める（途中停止時は作業場所と進捗を保持）。以下は統合確認後に行う。

## 手順 2　環境を判別する

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
WORKTREE_PATH=$(git rev-parse --show-toplevel)
```

`GIT_DIR != GIT_COMMON` なら、未コミットファイルと、Git 管理外のため `git worktree remove` で警告なく消える `.superpowers/` 残存ディレクトリを確認する。

```bash
git -C "$WORKTREE_PATH" status --porcelain -uall
find "$WORKTREE_PATH/.superpowers/sdd" "$WORKTREE_PATH/.superpowers/brainstorm" -mindepth 1 -maxdepth 1 -type d 2>/dev/null || true
```

いずれかに出力があれば、本人が扱いを決めるまで片付けを止める（手順 3）。

## 手順 3　作業場所を片付ける

外部管理の worktree と detached HEAD はそのまま残す。作業の破棄や未統合ブランチの強制削除はしない。手順 2 の値を保持し、削除対象外にある主リポジトリのルートへ移動する。

- **`GIT_DIR == GIT_COMMON`**: 通常リポジトリのため終了。
- **`WORKTREE_PATH` が `.worktrees/`、`worktrees/`、または指示指定の worktree 場所配下**: Superpowers 作成物として片付ける。
  - 手順 2 の 2 コマンドを再実行し、**両方とも空のときだけ**削除する。

```bash
git worktree remove "$WORKTREE_PATH"
git worktree prune
```

  - 出力がある、または `contains modified or untracked files` で拒否された場合は、worktree・ファイル・ブランチを残したまま次を尋ねる。

```
マージとテストは終わりました。<path> の以下のファイルはまだコミットされておらず、
Git 履歴を含めて他の場所にないため、worktree を削除する前に止めました。

<ファイル一覧>

a. <branch> にコミットしてから worktree を削除する
b. <主リポジトリのルート> に移動してから worktree を削除する
c. 完全に削除する
d. worktree をそのまま残す

どうしますか？
```

  - 選ばれた内容だけを実行する（無回答は `d`、代理で `c` を選ばない、削除後の復旧可と言わない）。`.superpowers/` の残存領域（他の計画・保存した画面案を含む）は主リポジトリへの移動・削除・残置のいずれかとし、コミットや `git add -f` はしない。手順 2 の両出力が空になってから削除する。
- **その他**: ホスト環境管理下のため残し、退出ツールがあれば使う。
