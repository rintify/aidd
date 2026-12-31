# 根本原因を追跡する

深い呼び出し位置のエラー（誤ディレクトリでの `git init`、誤パスでの DB 接続等）は、エラー箇所ではなく**呼び出しを逆方向にたどって最初の発生源を直し、あわせて `defense-in-depth.md` の多層防御を加える。**

スタックが長い、不正値の出所が不明、原因のテストを特定したい場合も使う。追える限り一段ずつ戻り、行き詰まったら観測を追加する。

## 追跡の手順（例: 空の `projectDir` でソース内に `git init` が実行された）

1. **症状を観察**: `Error: git init failed in ~/project/packages/core`
2. **直接の原因**: `execFileAsync('git', ['init'], { cwd: projectDir })`
3. **呼び出し元をさかのぼる**: `WorktreeManager.createSessionWorktree` ← `Session.initializeWorkspace` ← `Session.create` ← テストの `Project.create`
4. **渡った値を確認**: `projectDir === ''` のため `cwd` が `process.cwd()`（ソースコード側）に解決された。
5. **発生源を特定して修正**: テストが `beforeEach` 前に `setupCoreTest()` の初期値 `{ tempDir: '' }` を読んでいた。`tempDir` をゲッターにし、初期化前アクセスで例外を投げるよう発生源を修正する。

## 手動で追えない場合のスタックトレース観測

危険な操作の**直前**にログを入れる。テスト中はロガーが抑制され得るため `console.error()` を使い、秘密情報を除いた状況（引数・`cwd`・環境変数・時刻・`new Error().stack`）を出力する。

```typescript
async function gitInit(directory: string) {
  console.error('DEBUG git init:', {
    directory,
    cwd: process.cwd(),
    nodeEnv: process.env.NODE_ENV,
    time: new Date().toISOString(),
    stack: new Error().stack,
  });
  await execFileAsync('git', ['init'], { cwd: directory });
}
```

`npm test 2>&1 | grep 'DEBUG git init'` で実行し、テストファイル名・起点行番号・共通引数を特定する。

## テスト環境を汚すテストの切り分け

どのテストが不要ファイル等を生成するか不明なときは、同ディレクトリの `find-polluter.sh` で 1 件ずつ実行し最初の原因テストで停止する。引数の詳細はスクリプトを参照する。

```bash
# npm test がファイル指定に対応し、.git がまだない検証用コピーのルートで実行
bash /path/to/aidd/skills/systematic-debugging/find-polluter.sh '.git' 'src/**/*.test.ts'
```

上流の調査例（2025-10-03）では 5 段階さかのぼり、初期値を読むゲッターの修正と 4 層の防御で 1,847 件が成功し、環境汚染は 0 件だった。各層の役割は `defense-in-depth.md` の実例を参照する。
