# AIDD

[Superpowers 7.1.0](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195/skills) を基にした、Codex と Claude Code 用の日本語開発テンプレートです。実装は同じセッションで進め、起票前の Issue 案と実装後の差分を別の担当が確認します。配布単位はリポジトリ内のスキルです。上流のプラグインのインストールは不要です。

## 使い始める

シンボリックリンクが有効な環境でチェックアウトし、ルートで Codex または Claude Code を起動します。[共通方針](AGENTS.md) を読み、[using-superpowers](skills/using-superpowers/SKILL.md) から該当するスキルを選びます。実体は `skills/` に一組だけあり、`.agents/skills` と `.claude/skills` が同じ場所を参照します。上流のプラグインも導入している場合は、同名のスキルがこのリポジトリのファイルを参照しているか確認してください。

まずは既存のプロジェクトで、終了地点を明示して試せます。

> 退会後も以前の URL で共有資料を読める問題を調べ、対策を計画にまとめてください。起票、実装、push はしないでください。

既存リポジトリに移す場合は、`skills/`、参照用リンク、[LICENSE](LICENSE) を一緒に配置します。既存のスキル用ディレクトリがあれば個別の相対リンクを追加します。`AGENTS.md`、`CLAUDE.md`、`.github/` は導入先の固有の指示と重複しないよう統合します。作業用の `.superpowers/` と個人設定の `.local/` は Git の対象外にします。導入先にこの雛形のテスト用 package.json を上書きコピーする必要はありません。

## 原版からの変更

原版の 15 件のうち 11 件を同じ名前で残しました。独自スキルは追加していません。日本語の説明と例文を使い、プログラムが読み取る名前やコマンド、英語の出力例、コード内のコメントには原文も残しています。各スキルと共通方針の違いは次のとおりです。

| スキル | 引き継いだ役割と変更点 |
|---|---|
| [using-superpowers](skills/using-superpowers/SKILL.md) | 起動順、適用判断、環境別の資料。導入はリポジトリの指示ファイルから行い、委任の用途を独立レビューに絞ります。 |
| [brainstorming](skills/brainstorming/SKILL.md) | 対話、案の比較、試作、設計書、実装者の視点での点検。点検は自分で行い、[画面案サーバー](skills/brainstorming/visual-companion.md)の表示も日本語にしました。 |
| [writing-plans](skills/writing-plans/SKILL.md) | 計画書の保存、共通制約、レビュー重点項目、各タスクの入出力と検証方法。実行方式は同一セッションに固定します。 |
| [using-git-worktrees](skills/using-git-worktrees/SKILL.md) | 既存の分離環境の判定、標準機能の優先、分岐元の確認、環境構築、変更前の検査。 |
| [executing-plans](skills/executing-plans/SKILL.md) | タスク抽出、進捗の記録、再開、差分資料の生成。最終レビューは PR の独立レビューと兼ね、修正後は変更範囲を再確認します。 |
| [test-driven-development](skills/test-driven-development/SKILL.md) | 失敗、成功、整理のサイクルと[テスト設計](skills/test-driven-development/writing-good-tests.md)。新規テストの要否と、後から書いたテストの扱いは共通方針で指定します。 |
| [systematic-debugging](skills/systematic-debugging/SKILL.md) | 根本原因の調査、正常例との比較、仮説検証、修正。逆方向の追跡、多層防御、条件待ち、テストの切り分け用スクリプトを含みます。 |
| [verification-before-completion](skills/verification-before-completion/SKILL.md) | 実行結果、終了状態、失敗件数を照合してから完了を報告します。 |
| [requesting-code-review](skills/requesting-code-review/SKILL.md) | 比較範囲を特定し、[依頼の雛形](skills/requesting-code-review/code-reviewer.md)を使って独立した担当に渡します。 |
| [receiving-code-review](skills/receiving-code-review/SKILL.md) | 指摘をコードと照合し、修正、検証、技術的な反論を行います。 |
| [finishing-a-development-branch](skills/finishing-a-development-branch/SKILL.md) | 統合方法の選択、未コミットファイルの保護、後片付け。終了地点が決まっていれば再度選択を求めず、GitHub での統合は共通方針に従います。 |

**配布から除いた 4 件**

- `subagent-driven-development`　タスクごとに実装担当と確認担当を起動する方式。単独実行にも必要な `sdd-repo`、`sdd-workspace`、`task-brief`、`review-package` は [executing-plans の scripts](skills/executing-plans/scripts) に移し、呼び出し元とテストの参照先を合わせました。
- `dispatching-parallel-agents`　独立した作業を複数の担当に並列委任する手順。
- `writing-skills`　スキル自体の作成・評価用の手順。
- `diagnosing-superpowers`　セッション記録を調べて保守者向けの報告を作る手順。原版では七つの観点ごとに分析担当を並列で起動するため、除外しました。アプリの不具合調査には引き続き `systematic-debugging` を使います。

**実行方式に伴う変更**として、[Claude Code の補足](skills/using-superpowers/references/claude-code-tools.md)から、別の調整役がさらに実装とレビューを委任する手順を省きました。他の環境でも、委任の説明は独立レビューに使う範囲に合わせています。

**追加した運用**は [AGENTS.md](AGENTS.md)、[Issue テンプレート](.github/ISSUE_TEMPLATE)、[PR テンプレート](.github/pull_request_template.md)、[CI](.github/workflows/ci.yml) にあります。上流の配布用プラグイン、起動フック、公開用ツール一式は含めていません。上流を更新するときは基準コミットと新しい版の `skills/` と `LICENSE` を比較し、対象外の機能の追加と採用した手順の変更を区別します。対象の手順、例外、具体例、参照先、補助ファイルを原版と照合して更新します。

## GitHub の設定

GitHub に統合する場合は、管理者が既存の保護設定と権限を確認し、合意した変更だけを適用します。テンプレートをコピーしただけでは設定は移りません。

- main への直接 push、強制 push、削除を禁止し、管理者を含めて PR と最新の main の取り込みを必須にします。Squash マージだけを許可し、統合後の作業ブランチを自動削除します。
- 必須チェックは `ci` と `review`。既存の追加要件を維持します。ドラフト PR でも CI を動かし、同じ PR の古い実行は中止します。導入先では既存の書式、型、テスト、ビルドを反映した `ci` を使います。
- `review` は独立したレビューの結果を示すコミットステータスです。GitHub の標準の PR 承認とは区別します。CI はこの承認を自動発行しません。厳密な発行元制限が必要なら専用 GitHub App に発行権限を限定し、必須チェックの送信元も固定します。
- 試験用 PR で両方の結果を確認し、追加コミット後に新しい版の両方の成功がそろうまで統合できないことを確かめます。

以下は同一リポジトリ内での登録例です。独立した担当の承認を得て、根拠を PR に記録した後、登録権限のある依頼側が GitHub CLI で実行します。`pr` には PR 番号、`reviewed` には担当が確認した完全な SHA、`evidence` には結果を記録したコメントの URL を設定します。

```sh
(
  set -eu
  : "${pr:?}" "${reviewed:?}" "${evidence:?}"
  head=$(gh pr view "$pr" --json headRefOid --jq .headRefOid)
  test "$head" = "$reviewed" || exit 1
  gh api "repos/{owner}/{repo}/statuses/$reviewed" \
    -f context=review -f state=success -f target_url="$evidence" \
    -f description='独立レビューで承認済み'
)
```

要修正なら `failure`、保留なら `pending` を使い、説明も判定に合わせます。上の成功例を実行しないでください。登録できない場合は未承認です。

## ローカルでの検証

この雛形の検査には Git、Bash、Node.js 22 と npm を使います。ルートから次を実行します。

```sh
npm ci --prefix tests/brainstorm-server --ignore-scripts
npm test
```

上流の実行計画・作業領域のテストと画面案サーバーのテストを実行します。テストにはローカルのポートを使います。画面案を実際に使う際は、外部画像の読み込みを止めるため、起動前に `export SUPERPOWERS_DISABLE_TELEMETRY=1` を設定します。

## ライセンス

Superpowers © 2025 Jesse Vincent。原版の [MIT ライセンス](LICENSE) を同梱しています。
