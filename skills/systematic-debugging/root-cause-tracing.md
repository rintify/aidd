# 根本原因を追跡する

## 概要

不具合はしばしば呼び出しの深い位置に現れる。違うディレクトリで git init が走る、予期しない場所にファイルが作られる、誤ったパスでデータベースを開くなどだ。エラーが見えた場所を直したくなるが、それでは症状への対処にとどまる。

**原則。** 呼び出しを逆向きにたどって最初のきっかけを見つけ、発生源を修正する。

## 使う場面

```dot
digraph when_to_use {
    "深い位置で不具合が発生したか" [shape=diamond];
    "逆方向にたどれるか" [shape=diamond];
    "症状の箇所を直す" [shape=box];
    "最初のきっかけまでたどる" [shape=box];
    "さらに多層防御も加える" [shape=box];

    "深い位置で不具合が発生したか" -> "逆方向にたどれるか" [label="はい"];
    "逆方向にたどれるか" -> "最初のきっかけまでたどる" [label="はい"];
    "逆方向にたどれるか" -> "症状の箇所を直す" [label="いいえ、行き止まり"];
    "最初のきっかけまでたどる" -> "さらに多層防御も加える";
}
```

**次の場合に使う。**

- 入口から離れた実行中の深い位置でエラーが発生する
- スタックトレースの呼び出しの連鎖が長い
- 不正なデータの出所が分からない
- 問題を引き起こすテストやコードを特定したい

## 追跡の手順

### 1. 症状を観察する

```
Error: git init failed in ~/project/packages/core
```

### 2. 直接の原因を見つける

**どのコードが直接この事象を起こすか。**

```typescript
await execFileAsync('git', ['init'], { cwd: projectDir });
```

### 3. 呼び出し元を調べる

```typescript
WorktreeManager.createSessionWorktree(projectDir, sessionId)
  → called by Session.initializeWorkspace()
  → called by Session.create()
  → called by test at Project.create()
```

### 4. さらに上流へたどる

**どんな値が渡ったか。**

- `projectDir = ''`（空文字列）
- `cwd` に空文字列を渡すと `process.cwd()` に解決される
- それはソースコードのディレクトリだ

### 5. 発生源を見つける

**空文字列はどこから来たか。**

```typescript
const context = setupCoreTest(); // Returns { tempDir: '' }
Project.create('name', context.tempDir); // Accessed before beforeEach!
```

## スタックトレースを追加する

手動で追えない場合は観測用の処理を追加する。

```typescript
// Before the problematic operation
async function gitInit(directory: string) {
  const stack = new Error().stack;
  console.error('DEBUG git init:', {
    directory,
    cwd: process.cwd(),
    nodeEnv: process.env.NODE_ENV,
    stack,
  });

  await execFileAsync('git', ['init'], { cwd: directory });
}
```

**重要。** テスト中は `console.error()` を使う。ロガーの出力は抑制されて表示されないことがある。

**実行して記録する。**

```bash
npm test 2>&1 | grep 'DEBUG git init'
```

**スタックトレースの分析**

- テストファイルの名前を探す
- 呼び出しの起点の行番号を見つける
- 同じテスト、同じ引数などの共通点を特定する

## テスト環境を汚すテストを探す

テスト中に何かが生成されたものの、どのテストが原因か分からない場合は、同じディレクトリの切り分け用スクリプト `find-polluter.sh` を使う。

```bash
bash ./find-polluter.sh '.git' 'src/**/*.test.ts'
```

テストを一つずつ実行し、最初に環境を汚したものを見つけたら停止する。使い方はスクリプトを参照する。

## 実例　空の projectDir

**症状。** ソースコードがある `packages/core/` に `.git` が作られた。

**追跡した順序**

1. `git init` が `process.cwd()` で実行された。cwd 引数が空だった
2. WorktreeManager に空の projectDir が渡された
3. Session.create() が空文字列を渡した
4. テストが beforeEach の前に `context.tempDir` を読んだ
5. setupCoreTest() の初期の戻り値は `{ tempDir: '' }`

**根本原因。** 最上位の変数の初期化が空の値を参照していた。

**対策。** tempDir をゲッターにし、beforeEach より前に参照したら例外を投げるようにした。

**多層防御も追加した。**

- 第 1 層　Project.create() がディレクトリを検証
- 第 2 層　WorkspaceManager が空でないことを確認
- 第 3 層　NODE_ENV による制限で一時ディレクトリ外の git init を拒否
- 第 4 層　git init の前にスタックトレースを記録

## 重要な原則

```dot
digraph principle {
    "直接の原因を発見" [shape=ellipse];
    "一段上まで追えるか" [shape=diamond];
    "さかのぼる" [shape=box];
    "ここが発生源か" [shape=diamond];
    "発生源で修正" [shape=box];
    "各層に検証を追加" [shape=box];
    "不具合を防止" [shape=doublecircle];
    "症状だけを直さない" [shape=octagon, style=filled, fillcolor=red, fontcolor=white];

    "直接の原因を発見" -> "一段上まで追えるか";
    "一段上まで追えるか" -> "さかのぼる" [label="はい"];
    "一段上まで追えるか" -> "症状だけを直さない" [label="いいえ"];
    "さかのぼる" -> "ここが発生源か";
    "ここが発生源か" -> "さかのぼる" [label="いいえ、続ける"];
    "ここが発生源か" -> "発生源で修正" [label="はい"];
    "発生源で修正" -> "各層に検証を追加";
    "各層に検証を追加" -> "不具合を防止";
}
```

**エラーが見えた場所だけを直さない。** 最初のきっかけまでさかのぼる。

## スタックトレースのこつ

- **テスト中**　出力が抑制され得るロガーより `console.error()` を使う。
- **操作前**　失敗後を待たず、危険な操作を行う前に記録する。
- **状況を記録**　ディレクトリ、現在地、環境変数、時刻。秘密情報は含めない。
- **スタックの取得**　`new Error().stack` で呼び出し全体を調べる。

## 実際の効果

上流の 2025 年 10 月 3 日の調査例。

- 5 段階さかのぼって根本原因を特定
- 発生源のゲッターで検証
- 4 層の防御を追加
- 1,847 件のテストが成功し、環境の汚染は 0 件
