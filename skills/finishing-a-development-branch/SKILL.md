---
name: finishing-a-development-branch
description: 実装を終えてすべてのテストが通り、作業の統合方法を決める段階で使う。
---

# 開発ブランチの作業を終える

## 概要

**原則。** テストを確認 → 環境を判別 → 選択肢を提示 → 選ばれた方法で実行 → 後片付け。

**開始時に伝える。** 「finishing-a-development-branch を使って作業を仕上げます。」

## 一度もコミットされていないファイルを独断で消さない

worktree 内でまだコミットされていないファイルや変更（`git status --porcelain` に出るもの）は、他のブランチや Git 履歴に現在の内容がなく、復旧できないものとして扱う。どの方法でも勝手に消さない。`rm`、`git clean`、`git stash`、`git checkout`、`git restore`、`git worktree remove --force` をこの目的で使わない。「片付けて」「worktree を消して」「ブランチを削除して」にこれらのファイルは含まれない。個別のファイルを示して本人が答えた範囲だけが対象になる。

質問が飛ばされた、対話できない、返事がないなどの場合の答えは**保持する**。ファイルとその worktree をそのまま残し、他の作業を終え、最終報告にファイル一覧と質問を含める。

## 手順 1　テストを確認する

プロジェクトのテスト一式（`npm test`、`cargo test`、`pytest`、`go test ./...` など）を実行する。

**失敗した場合**は失敗を報告して停止する。選択肢を示すのは全体の成功後。

```
テストが <N> 件失敗しました。完了前に修正が必要です。
［失敗内容を示す］
```

**成功したら**手順 2 に進む。

## 手順 2　環境を判別する

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
# Capture now, while still inside the workspace — Step 5 changes directory
# before cleanup (Step 6) needs this value
WORKTREE_PATH=$(git rev-parse --show-toplevel)
```

`GIT_DIR != GIT_COMMON` なら、この worktree にしかないファイルを列挙する。

```bash
git status --porcelain -uall
```

何か表示されたら、本人がその扱いを決めるまで worktree を片付けられない（手順 6）。テストと、選択済みの統合は進められる。

Superpowers の計画専用の作業領域と永続化された画面案のセッションは、自らを Git 管理の対象外にする。`git status` に出ず、手順 6 の `git worktree remove` が警告なしで消すので、worktree のルートから次の残存ディレクトリも確認する。

```bash
find .superpowers/sdd .superpowers/brainstorm -mindepth 1 -maxdepth 1 -type d 2>/dev/null || true
```

表示されたディレクトリ（未完の計画、別の計画の作業領域、`--project-dir` で保存した画面案のセッション）は先ほどの一覧と同じ扱いになる。本人が決定するまで片付けを止める（手順 6）。

選択肢と後片付けの方法を以下のように決める。

| 状態 | 選択肢 | 後片付け |
|---|---|---|
| `GIT_DIR == GIT_COMMON`（通常のリポジトリ） | 標準の三つ | 対象の worktree なし |
| `GIT_DIR != GIT_COMMON`、名前付きブランチ | 標準の三つ | 作成元に合わせる（手順 6） |
| `GIT_DIR != GIT_COMMON`、detached HEAD | マージを除く二つ | 外部の管理に任せ、そのままにする |

## 手順 3　分岐元のブランチを決める

基準は作業が分岐したブランチ。計画、会話、追跡先に示されることが多い。不明なら「このブランチの分岐元は <最も可能性が高い候補> で合っていますか」と聞く。誤った分岐元への統合を戻す費用は大きいのでマージ前に確かめる。

## 手順 4　選択肢を提示する

AIDD で終了地点や GitHub での統合が既に決まっている場合は、その選択を引き継ぐ。未指定で本人の判断が必要な場合には以下を使う。

**通常のリポジトリと名前付きブランチの worktree では次の三つを示す。**

```
実装が完了しました。どのように進めますか？

1. ローカルで <base-branch> にマージする
2. push してプルリクエストを作る
3. 今のブランチをそのまま残す（後で自分で対応する）

どれにしますか？
```

**detached HEAD では次の二つを示す。**

```
実装が完了しました。外部管理の作業場所で detached HEAD の状態です。

1. 新しいブランチとして push し、プルリクエストを作る
2. そのまま残す（後で自分で対応する）

どれにしますか？
```

この一覧に限って簡潔に提示する。作業の破棄は本人から明示的に頼まれた場合だけ扱う（後述の「本人が作業の破棄を求めたとき」）。統合の判断は本人に属するので、答えを待つ。

## 手順 5　選ばれた方法を実行する

### 選択肢 1　ローカルでマージする

```bash
# Get main repo root for CWD safety
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"

# Merge first — verify success before removing anything
git checkout <base-branch>
git pull
git merge <feature-branch>

# Verify tests on merged result
<test command>
```

マージ結果でテストが失敗したら止まり、worktree とブランチを残して調べる。まだ push していないのでマージはローカルにあり、復旧できる。

マージ結果が成功したら worktree を片付け（手順 6）、その後ブランチを削除する。

```bash
git branch -d <feature-branch>
```

### 選択肢 2　push して PR を作る

```bash
git push -u origin <feature-branch>
# From a detached HEAD, name the new branch on the remote:
# git push origin HEAD:refs/heads/<new-branch>
```

その後、ホスティング先のツールで `<base-branch>` に向けてプルリクエストまたはマージリクエストを作る。CLI がある場合はそれを使う。多くのサービスで push 時に表示される作成 URL も使える。リポジトリの PR テンプレートと規約があれば従い、本人に URL を報告する。

計画の実行担当が最終報告で見送った軽微な指摘や保留事項を挙げたなら、PR 本文の「見送り事項」（Deferred items）にそれらの行を転記する。本人がレビューする場所であり、セッション終了後も残る。

PR の指摘を受けて修正を繰り返すので worktree は保持する。AIDD で統合まで依頼されている場合は [GitHub の手順](../../AGENTS.md) に従って続ける。

### 選択肢 3　そのまま残す

「ブランチ <name> を残し、worktree を <path> に保持しました」と報告する。

### 本人が作業の破棄を求めたとき

破棄の明示的な依頼に対してだけこの手順を使う。まず確認を取る。

```
次のものを完全に削除します。
- ブランチ <name>
- 全コミット <commit-list>
- <path> の worktree

確定する場合は discard と入力してください。
```

正確にその確認が届くまで待つ。届いたら次を実行する。

```bash
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"
```

その後 worktree を片付け（手順 6）、ブランチを強制削除する。

```bash
git branch -D <feature-branch>
```

## 手順 6　作業場所を片付ける

**選択肢 1 と破棄の確認後に適用する。** 2 と 3 は必ず worktree を保持する。どちらの呼び出し元でも、既に主リポジトリのルートへ移動していること。worktree の削除は必ず外から行う。移動前に手順 2 で取得した `GIT_DIR`、`GIT_COMMON`、`WORKTREE_PATH` を使う。

**`GIT_DIR == GIT_COMMON`** なら通常のリポジトリで、片付ける worktree はない。ここで終了する。

**`WORKTREE_PATH` が `.worktrees/`、`worktrees/`、または指示で指定された worktree 用の場所の下なら**、Superpowers が作成したものとして片付けを担当する。

`"$WORKTREE_PATH"` に対して手順 2 の両方の確認を再実行する。`git -C "$WORKTREE_PATH" status --porcelain -uall` と `find "$WORKTREE_PATH/.superpowers/sdd" "$WORKTREE_PATH/.superpowers/brainstorm" -mindepth 1 -maxdepth 1 -type d 2>/dev/null || true` が両方とも何も表示しない場合だけ下の処理を実行する。`git worktree remove` は `.superpowers/` を警告なく消す。

```bash
git worktree remove "$WORKTREE_PATH"
git worktree prune  # Self-healing: clean up any stale registrations
```

**削除が拒否された場合**（`contains modified or untracked files`）、または手順 2 にファイルが出た場合、その worktree にしかない未コミットの計画、メモ、試作がある。ここで片付けを止める。worktree、ファイル、ブランチのすべてをそのままにして尋ねる。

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

選ばれた内容だけを行う。回答がなければ d として残す。本人の代わりに c を選ばない。削除したファイルを復旧できると伝えない。

`.superpowers/` 内のディレクトリはローカルの一時作業と画面案に使うもの。主リポジトリに移す、削除する、worktree を残す、のいずれかにする。コミットや `git add -f` は行わない。手順 2 の両方が空になってから worktree を削除する。

**その他の場合**はホスト環境の管理下にあるので残す。作業場所から退出するツールが用意されていればそれを使う。

## 早見表

| 選択肢 | マージ | push | worktree を残す | ブランチを削除 |
|---|---|---|---|---|
| 1. ローカルマージ | はい | — | — | はい |
| 2. PR 作成 | — | はい | はい | — |
| 3. そのまま | — | — | はい | — |
| 破棄（明示的な依頼のみ） | — | — | — | はい（強制） |

## 省略したくなったとき

| 考え | 対処 |
|---|---|
| 「このセッションでさっき通った」 | 統合するツリーで一式を実行する。成功が証明するのは実行した版だけ。 |
| 「明らかに統合してほしいはず」 | 本人が決める。未決なら選択肢を示して待つ。 |
| 「もうこの機能は要らなそう。破棄を提案しよう」 | 選択肢は既にそろっている。破棄は明示的に頼まれたときだけ。 |
| 「『うん、消して』で確認は済んだ」 | 破棄を許可する確認語は `discard` だけ。 |
| 「PR があるから worktree は邪魔」 | 指摘はそこで直す。統合まで残す。 |
| 「この別の worktree も古そうなので片付けよう」 | .worktrees/、worktrees/、明示された場所の管理対象だけを扱う。それ以外はホストのもの。 |
| 「拒否された。--force で片付けを終えよう」 | ここだけにあるファイルを完全に失う。本人に見せて聞く。 |
| 「先に未追跡ファイルを消せば --force は要らない」 | 同じ損失を招く。この場面での rm、git clean、git stash はいずれも削除として扱う。一覧を示して聞く。 |
| 「片付ける指示にこれも入る」 | 本人はまだそのファイルを見ていない。具体的に尋ねる。 |
| 「質問を飛ばされたから自分で決めよう」 | 無回答は了承にならない。ファイルと worktree を残し、最終報告で聞く。 |
| 「単なるメモだ」 | 価値を判断できるのは本人だけ。 |
| 「Git 履歴から復元できる」 | 未コミットのファイルは履歴にない。消せば失われる。 |
| 「マージ結果の失敗はたぶん不安定なテストだ」 | 統合結果が失敗したら止まる。調査中はブランチと worktree を維持する。 |
| 「分岐元は当然 main」 | 分岐点を確かめるか尋ねる。分岐元を誤ると戻す費用が大きい。 |
| 「push が拒否されたので強制しよう」 | リモートの変化を調べる。強制 push は本人からの明示的な依頼がある場合に限る。 |
