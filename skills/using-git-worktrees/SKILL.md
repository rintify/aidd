---
name: using-git-worktrees
description: 現在の作業場所から分離したい機能開発の開始時、または実装計画を実行する前に使う。環境の標準機能を優先し、必要なら Git worktree で隔離する。
---

# Git worktree を使う

## 概要

作業を隔離された場所で進められるようにする。利用環境が用意している機能を優先する。標準機能が利用できない場合に限り、手動で Git worktree を作る。

**原則**　既に隔離されているか調べ、次に環境の標準機能、最後に Git を使う。実行環境の管理方法に逆らわない。

**開始時に伝える。** 「using-git-worktrees を使って作業場所を分けます。」

## 手順 0　既に隔離されているか調べる

**作成前に必ず現在の作業場所を調べる。**

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
START_HEAD=$(git rev-parse --verify HEAD 2>/dev/null || echo unborn)
printf 'GIT_DIR=%s\nGIT_COMMON=%s\nBRANCH=%s\nSTART_HEAD=%s\n' "$GIT_DIR" "$GIT_COMMON" "$BRANCH" "$START_HEAD"
```

手順 1a で標準機能が新しい worktree を作る場合に備え、表示された `START_HEAD`（`<START_HEAD>`）を控える。

**サブモジュールを区別する。** worktree 内だと判断する前に次を確認する。

```bash
# If this returns a path, you're in a submodule, not a worktree — treat as normal repo
git rev-parse --show-superproject-working-tree 2>/dev/null
```

**サブモジュールでなく `GIT_DIR != GIT_COMMON` なら**、既にリンクされた worktree 内にいる。もう一つ作らず、手順 2 の環境構築へ進む。

ブランチの状態と一緒に伝える。

- ブランチ上なら「既に `<path>` の隔離された作業場所で、ブランチ `<name>` を使用しています。」
- detached HEAD なら「既に `<path>` で作業が分離されています。外部管理の detached HEAD なので仕上げ時にブランチ作成が必要です。」

**`GIT_DIR == GIT_COMMON` またはサブモジュールなら**、通常のチェックアウトとして扱う。

worktree の希望が指示にあるか確認する。指定がなければ作成前に承諾を得る。

> 現在のブランチに変更が及ばないよう、別の worktree を用意しますか？

指定済みなら聞き直さず従う。断られたらその場で作業し、手順 2 へ進む。

## 手順 1　隔離された作業場所を作る

**次の二つを順に試す。**

### 1a　環境の標準機能を優先する

手順 0 で隔離が選ばれたら、`EnterWorktree` や `create_worktree` のようなツール、`/worktree` コマンド、`--worktree` オプションなどを調べる。利用可能ならそれを使い、基準版を指定できる場合は `<START_HEAD>` を渡す。手順 2 に進む前に基準コミットを確認する。

標準機能は後から読み込める場合がある。利用可能なツールを検索してから判断する。**新しい worktree の中で作業する。** `EnterWorktree` のように現在地を移すものも、`create_worktree` のように新しいパスを返すだけのものもある。以下の照合から環境構築、以降の作業まで、すべて新しい場所で行う。

**基準版を確認する。** `<START_HEAD>` が `unborn` ならこの確認を省く。 標準機能はリモートの既定ブランチから作り、書いたばかりの計画など未送信のコミットを取りこぼすことがある。`<START_HEAD>` を控えた値に置き換え、新しい worktree で実行する。

```bash
if [ "$(git rev-parse HEAD)" != "<START_HEAD>" ]; then
    if git merge-base --is-ancestor HEAD "<START_HEAD>"; then
        git merge --ff-only "<START_HEAD>"
    elif ! git merge-base --is-ancestor "<START_HEAD>" HEAD; then
        echo "DIVERGED: worktree=$(git rev-parse --short HEAD) start=<START_HEAD>"
    fi
fi
```

`DIVERGED:` が出た場合や `git merge --ff-only` が失敗した場合は停止する。リセットする前にどのコミットを基準にするか本人に聞く。それ以外は手順 2 へ進む。

標準機能がないときだけ手順 1b に進む。

### 1b　Git で作る場合

**手順 1a が使えない場合に限る。** Git で手動作成する。

#### ディレクトリを選ぶ

次の優先順に従う。ファイルシステムの状態より明示された希望を優先する。

1. **指示の中に場所の指定があるか確認する。** あれば聞き直さず使う。
2. **プロジェクト内の既存の場所を確認する。**

   ```bash
   ls -d .worktrees 2>/dev/null     # 優先（隠しディレクトリ）
   ls -d worktrees 2>/dev/null      # 代替
   ```

   あれば使う。両方あれば `.worktrees` を選ぶ。
3. **ほかに指示がない場合**はルートの `.worktrees/` を使う。

#### 安全性の確認（プロジェクト内だけ）

リポジトリ外に指定された場合は省く。外部パスに対して `git check-ignore` は 128 で終了する。

**プロジェクト内に作る前に必ず Git の対象外か確かめる。** 先ほど選んだ場所（例 `.worktrees`）を代入する。

```bash
git check-ignore -q "<project-local-worktree-dir>/"
```

**対象外でない場合（終了値 1）** は `.gitignore` に追加し、変更をコミットして進む。

**理由**　作業ツリーの中身を誤ってリポジトリにコミットするのを防ぐ。

#### worktree を作成する

```bash
# Determine path based on chosen location
worktree_path="$LOCATION/$BRANCH_NAME"

git worktree add "$worktree_path" -b "$BRANCH_NAME"
cd "$worktree_path"
```

**サンドボックスで拒否された場合。** `git worktree add` が権限エラーなら、作成を阻まれたため現在の場所で進めると伝える。そこで環境構築と変更前のテストを行う。

## 手順 2　プロジェクトの環境を整える

構成を検出して適切な準備を行う。

```bash
# Node.js
if [ -f package.json ]; then npm install; fi

# Rust
if [ -f Cargo.toml ]; then cargo build; fi

# Python
if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
if [ -f poetry.lock ] || grep -q '\[tool\.poetry\]' pyproject.toml 2>/dev/null; then poetry install; fi

# Go
if [ -f go.mod ]; then go mod download; fi
```

## 手順 3　変更前の検査を行う

作業開始時の状態をテストで確認する。

```bash
# Use project-appropriate command
npm test / cargo test / pytest / go test ./...
```

**失敗したら**内容を報告し、先に進むか原因を調べるかを確認する。

**通ったら**準備完了を伝える。

### 報告例

```
<絶対パス> に worktree を用意しました。
テストは <N> 件成功、失敗は 0 件です。
<機能名> の実装を始められます。
```

## 早見表

| 状況 | 行動 |
|---|---|
| 既にリンクされた worktree | 作成を省く（手順 0） |
| サブモジュール | 通常のリポジトリとして扱う（手順 0） |
| 標準の worktree 機能がある | それを使う（手順 1a） |
| 標準機能がない | Git で作成（手順 1b） |
| `.worktrees/` がある | Git の対象外か確認して使う |
| `worktrees/` がある | Git の対象外か確認して使う |
| 両方ある | `.worktrees/` を使う |
| どちらもない | 指示を確認してから既定の `.worktrees/` |
| 対象外になっていない | .gitignore に追加してコミット |
| 作成権限がない | サンドボックスの代替手順で現在地を使う |
| 変更前の検査が失敗 | 報告して確認 |
| package.json や Cargo.toml がない | 該当しない依存関係の導入は省略 |
| 複数のリポジトリにまたがる | 各リポジトリに同じブランチ名の worktree を用意する |

## 省略したくなったとき

| 考え | 確認すべきこと |
|---|---|
| 「明らかに worktree ではない」 | 手順 0 を実行する。環境が作った作業場所もサブモジュールも目視では間違う。 |
| 「標準機能を探すより git worktree add のほうが速い」 | EnterWorktree などは配置、ブランチ、後片付けを管理する。迂回すると環境から見えず管理できない状態が生まれる。最も多い間違いだ。 |
| 「当然 Git の対象外だろう」 | git check-ignore を実行する。対象外でなければツリー全体がコミットされる。 |
| 「名前は何でもよい」 | 明示された指示、既存の場所、既定の .worktrees/ の順。 |
| 「作りたてだからテストは後でよい」 | 開始時に壊れていると後の失敗の原因が曖昧になる。今テストし、失敗したまま進むかは人が決める。 |
