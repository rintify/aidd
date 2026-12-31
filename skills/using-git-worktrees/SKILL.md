---
name: using-git-worktrees
description: 機能開発や実装計画の開始時に作業場所を隔離するときに使う。環境の標準機能を優先し、必要なら Git worktree を使う。
---

# Git worktree を使う

**優先順**: 既存の隔離確認 → 環境の標準機能 → 手動の Git worktree。開始時に「using-git-worktrees を使って作業場所を分けます。」と伝える。

## 手順 0　既に隔離されているか調べる

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
START_HEAD=$(git rev-parse --verify HEAD 2>/dev/null || echo unborn)
printf 'GIT_DIR=%s\nGIT_COMMON=%s\nBRANCH=%s\nSTART_HEAD=%s\n' "$GIT_DIR" "$GIT_COMMON" "$BRANCH" "$START_HEAD"
git rev-parse --show-superproject-working-tree 2>/dev/null # パスが出ればサブモジュール（通常リポジトリ扱い）
```

`<START_HEAD>` は手順 1a 用に控える。

- **サブモジュールでなく `GIT_DIR != GIT_COMMON`**: 既にリンク済み worktree 内のため新規作成せず手順 2 へ進み、作業場所とブランチ名を伝える。外部管理の detached HEAD なら仕上げ時にブランチ作成が必要と伝える。
- **通常チェックアウト（`GIT_DIR == GIT_COMMON` またはサブモジュール）**: 指示に worktree 指定があればそのまま従い、なければ「現在のブランチに変更が及ばないよう、別の worktree を用意しますか？」と確認する。断られたらその場で手順 2 へ進む。

## 手順 1　隔離された作業場所を作る

### 1a　環境の標準機能を優先する

遅延ロードされ得る標準機能（`EnterWorktree`、`create_worktree`、`/worktree`、`--worktree` 等）を検索し、利用可能なら必ず使い、基準版を指定できれば `<START_HEAD>` を渡す。以後の照合・構築・実装はすべて新しい worktree 内で行う。

`<START_HEAD>` が `unborn` でなければ、未送信コミットの取りこぼしがないか新しい worktree で確認する。

```bash
if [ "$(git rev-parse HEAD)" != "<START_HEAD>" ]; then
    if git merge-base --is-ancestor HEAD "<START_HEAD>"; then
        git merge --ff-only "<START_HEAD>"
    elif ! git merge-base --is-ancestor "<START_HEAD>" HEAD; then
        echo "DIVERGED: worktree=$(git rev-parse --short HEAD) start=<START_HEAD>"
    fi
fi
```

`DIVERGED:` や `git merge --ff-only` 失敗時は停止し、リセット前にどのコミットを基準にするか本人に聞く。標準機能がない場合のみ 1b へ進む。

### 1b　Git で作る場合

1. **場所の優先順**: 明示指定 → 既存の `.worktrees` → 既存の `worktrees` → 既定のルート `.worktrees/`（複数リポジトリにまたがる場合は各リポジトリに同名ブランチの worktree を作る）。
2. **誤コミットを防ぐための対象外確認（プロジェクト内のみ）**: `git check-ignore -q "<project-local-worktree-dir>/"` を確認し、終了値 1 なら `.gitignore` へ追記してコミットする（リポジトリ外では終了値 128 になるため省略）。
3. **作成**:

```bash
worktree_path="$LOCATION/$BRANCH_NAME"
git worktree add "$worktree_path" -b "$BRANCH_NAME"
cd "$worktree_path"
```

権限エラーで拒否された場合は許可された別場所や標準機能を確認し、隔離できなければ現状を変更せず原因と必要権限を伝える。

## 手順 2　プロジェクトの環境を整える

存在する構成ファイルに応じて依存関係を導入する（該当ファイルがなければ省略）。

```bash
if [ -f package.json ]; then npm install; fi
if [ -f Cargo.toml ]; then cargo build; fi
if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
if [ -f poetry.lock ] || grep -q '\[tool\.poetry\]' pyproject.toml 2>/dev/null; then poetry install; fi
if [ -f go.mod ]; then go mod download; fi
```

## 手順 3　変更前の検査を行う

プロジェクトのテスト一式（`npm test` / `cargo test` / `pytest` / `go test ./...` 等）を実行する。

- 環境不足なら補って再実行する。
- 既存の不具合で失敗したら内容を報告し、先へ進むか原因を調べるか確認する。
- 通ったら作業場所の絶対パス・テスト成功件数（失敗 0 件）・作業開始可能である旨を報告する。
