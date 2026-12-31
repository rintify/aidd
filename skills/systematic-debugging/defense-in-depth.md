# 複数の層でデータを検証する

1 か所の検証は別経路・リファクタリング・モックですり抜けられる。**データが通過するすべての層で検証し、構造的に同じ不具合を起こせないようにする。**

## 四つの層

### 第 1 層　入口での検証（API 境界で不正入力を拒否）

```typescript
function createProject(name: string, workingDirectory: string) {
  if (!workingDirectory?.trim()) throw new Error('workingDirectory cannot be empty');
  if (!existsSync(workingDirectory)) throw new Error(`workingDirectory does not exist: ${workingDirectory}`);
  if (!statSync(workingDirectory).isDirectory()) throw new Error(`workingDirectory is not a directory: ${workingDirectory}`);
}
```

### 第 2 層　業務ロジックの検証（操作に必要な前提を保証）

```typescript
function initializeWorkspace(projectDir: string, sessionId: string) {
  if (!projectDir) throw new Error('projectDir required for workspace initialization');
}
```

### 第 3 層　実行環境に応じた制限（特定環境での危険操作を拒否）

```typescript
import { tmpdir } from 'node:os';
import { resolve, normalize, sep } from 'node:path';

async function gitInit(directory: string) {
  if (process.env.NODE_ENV === 'test') {
    const normalized = normalize(resolve(directory));
    const tmpDir = normalize(resolve(tmpdir()));
    const prefix = tmpDir.endsWith(sep) ? tmpDir : tmpDir + sep;
    if (normalized !== tmpDir && !normalized.startsWith(prefix)) {
      throw new Error(`Refusing git init outside temp dir during tests: ${directory}`);
    }
  }
}
```

### 第 4 層　デバッグ用の観測（すり抜け時の調査用ログ）

```typescript
async function gitInit(directory: string) {
  logger.debug('About to git init', { directory, cwd: process.cwd(), stack: new Error().stack });
}
```

## 適用手順

1. 不正値の発生源と利用箇所までのデータ流を洗い出す（`root-cause-tracing.md`）。
2. データが通る全箇所を列挙し、上記 4 層の検証を配置する。
3. 各層を個別に検証する。例えば入口を迂回しても業務層で検出できるかを試す。

## 実例　空の `projectDir` でソース内に `.git` ができた

テスト準備で空文字が `Project.create` → `WorkspaceManager.createWorkspace` に渡り、`process.cwd()` で `git init` が走った。各層で異なる問題を捉えた。

1. `Project.create` で空値・存在・書き込み可否を検査したが、別経路は入口を通らなかった。
2. `WorkspaceManager` でも空値を拒否したが、モック経由では検査が抜けた。
3. `WorktreeManager` がテスト環境で一時ディレクトリ外の初期化を拒否し、環境固有の誤操作を防いだ。
4. 初期化直前のスタック記録から誤用経路を特定した。発生源の修正と検証結果は `root-cause-tracing.md` の調査例を参照する。
