# 複数の層でデータを検証する

## 概要

不正なデータによる不具合を直すとき、一か所に検証を加えれば十分に思える。しかし別のコード経路、リファクタリング、モックを通ると、その検証を通らないことがある。

**原則。** データが通るすべての層で検証し、構造上同じ不具合が起きないようにする。

## なぜ複数の層が必要か

一か所の検証で「不具合を直した」と言える。複数の層で守ることで「不具合が起こり得なくなった」と言えるようにする。

各層が検出するものは異なる。

- 入口で大半の不具合を見つける
- 業務ロジックで境界条件を検出する
- 環境の制限で特定の状況で危険な操作を防ぐ
- 他の層をすり抜けたときにデバッグログが役立つ

## 四つの層

### 第 1 層　入口での検証

**目的。** API の境界で明らかに不正な入力を拒否する。

```typescript
function createProject(name: string, workingDirectory: string) {
  if (!workingDirectory || workingDirectory.trim() === '') {
    throw new Error('workingDirectory cannot be empty');
  }
  if (!existsSync(workingDirectory)) {
    throw new Error(`workingDirectory does not exist: ${workingDirectory}`);
  }
  if (!statSync(workingDirectory).isDirectory()) {
    throw new Error(`workingDirectory is not a directory: ${workingDirectory}`);
  }
  // ... proceed
}
```

### 第 2 層　業務ロジックの検証

**目的。** その操作にとって意味のあるデータか確かめる。

```typescript
function initializeWorkspace(projectDir: string, sessionId: string) {
  if (!projectDir) {
    throw new Error('projectDir required for workspace initialization');
  }
  // ... proceed
}
```

### 第 3 層　実行環境に応じた制限

**目的。** 特定の状況で危険な操作を防ぐ。

```typescript
import { tmpdir } from 'node:os';
import { resolve, normalize, sep } from 'node:path';

async function gitInit(directory: string) {
  // In tests, refuse git init outside temp directories
  if (process.env.NODE_ENV === 'test') {
    const normalized = normalize(resolve(directory));
    const tmpDir = normalize(resolve(tmpdir()));
    const prefix = tmpDir.endsWith(sep) ? tmpDir : tmpDir + sep;

    if (normalized !== tmpDir && !normalized.startsWith(prefix)) {
      throw new Error(
        `Refusing git init outside temp dir during tests: ${directory}`
      );
    }
  }
  // ... proceed
}
```

### 第 4 層　デバッグ用の観測

**目的。** 後で原因を調べられるように実行時の状況を記録する。

```typescript
async function gitInit(directory: string) {
  const stack = new Error().stack;
  logger.debug('About to git init', {
    directory,
    cwd: process.cwd(),
    stack,
  });
  // ... proceed
}
```

## 適用方法

不具合を発見したら次の順で進める。

1. **データの流れを追う。** 不正値がどこで生まれ、どこで使われたか。
2. **確認箇所を洗い出す。** データが通過する箇所をすべて列挙する。
3. **各層に検証を加える。** 入口、業務、環境、デバッグ。
4. **各層を検証する。** 第 1 層を通らない場合も第 2 層で検出できるか確かめる。

## 実例

空の `projectDir` によってソースコード内で `git init` が実行された。

**データの流れ**

1. テスト準備で空の文字列
2. `Project.create(name, '')`
3. `WorkspaceManager.createWorkspace('')`
4. `process.cwd()` で `git init` が実行された

**追加した四つの層**

- 第 1 層　`Project.create()` が空でないこと、存在すること、書き込み可能なことを確認
- 第 2 層　`WorkspaceManager` が projectDir が空でないことを確認
- 第 3 層　テストでは `WorktreeManager` が一時ディレクトリ外での git init を拒否
- 第 4 層　git init 前にスタックトレースを記録

**結果。** 1,847 件のテストがすべて成功し、不具合を再現できなくなった。

## 重要な発見

四つの層はすべて必要だった。テスト中にそれぞれが他の層で見逃した問題を検出した。

- 別のコード経路が入口での検証を通らなかった
- モックを経由すると業務ロジックの検証が抜けた
- 環境によって異なる境界条件には環境別の制限が必要だった
- デバッグログで構造的な誤用が判明した

**一か所の検証で終わらせない。** 各層に確認を入れる。
