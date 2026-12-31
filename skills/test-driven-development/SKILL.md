---
name: test-driven-development
description: 機能実装や不具合修正で製品コードを書く前に使い、検証方法の選定と TDD サイクルを適用する。
---

# テスト駆動開発（TDD）

## 検証方法

**テスト追加前に、何が壊れると誰が困るか、既存の検証で検出できるかを確かめる。** 以下は依頼者と合意した基準で、機能追加・修正・リファクタリング・試作・自動生成コード・設定・レビューを含む全工程に適用する。

- **データ保護・権限・業務ルール・状態整合性・操作結果**: まず既存検査を使う。繰り返し防ぐべき失敗を見逃す場合に限り、検出できる最軽量の層にテストを追加する（同じ結果を複数層で重複検証しない）。
- **新規テストを書く場合**: 原則として実装前に書き、失敗理由と実装後の成功を記録する。後から書いた場合も実装は消さず、隔離環境で狙った失敗を検出できるか確認する。レビュアーは `skills/requesting-code-review/code-reviewer.md` の「テストの検出力」に従って検証する。
- **外観・文言・配置・演出のみの変更**: 実画面で確認する（見た目や文言だけを固定するテストは作らない）。
- **設定や手順の変更**: 実際に試す。
- **テストを追加しない場合**も、選んだ検証方法と結果を残す。

## TDD サイクル（新規自動テストが必要な場合）

テスト作成・変更時は [良いテストの書き方](writing-good-tests.md) に従う。不具合は修正前に再現し、修正後に同条件で解消を確認する。新規自動テストが必要な挙動ごとに次の手順を繰り返す。

1. **RED（失敗するテストを 1 つ書く）**: 1 つの挙動を明確な名前で実コードに対して検証する（モックは避けられない場合のみ）。
2. **RED の確認（必須）**: 対象テストを実行し（例 `npm test path/to/test.test.ts`）、メッセージから未実装による失敗か、入力ミスや実行エラーかを見分ける。既に通るならテストを、実行エラーならその原因を直し、狙った失敗になるまで再実行する。
3. **GREEN（最小実装）**: テストを通す最も単純なコードだけを書く（過剰設計・ついで改善・整理は混ぜない）。
4. **GREEN の確認（必須）**: 対象テストに加え、**プロジェクト全体のテスト一式**（引数なしの `npm test` / `pytest` / `cargo test` 等）を実行し、全成功・警告やエラーなしを確認する。失敗したらテストではなく実装を直す。指定ファイルが一つでも検証範囲は狭めない。他のテストの破損もその場で直し、既存失敗も名前を挙げて報告する。
5. **REFACTOR（整理）**: 成功後に限り、挙動を追加せず重複除去や命名改善を行い、全体テストの成功を維持する。

### 良い例・悪い例

```typescript
// ✅ 2 回失敗し、3 回目で成功する挙動を検証
test('succeeds on the third attempt after two failures', async () => {
  let attempts = 0;
  const op = () => (++attempts < 3 ? Promise.reject(new Error('fail')) : Promise.resolve('ok'));
  expect(await retryOperation(op)).toBe('ok');
  expect(attempts).toBe(3);
});

// ✅ この挙動を満たす最小実装
async function retryOperation<T>(op: () => Promise<T>): Promise<T> {
  for (let attempt = 1; ; attempt++) {
    try { return await op(); }
    catch (error) { if (attempt === 3) throw error; }
  }
}

// ❌ 未要求の設定まで追加する過剰設計
// options?: { maxRetries?: number; backoff?: 'linear' | 'exponential'; onRetry?: () => void }

// ❌ 名前が曖昧でモックの呼び出し回数しか見ていない
test('retry works', async () => {
  const mock = jest.fn().mockRejectedValueOnce(new Error()).mockResolvedValueOnce('ok');
  await retryOperation(mock);
  expect(mock).toHaveBeenCalledTimes(2);
});
```

テスト名が `test1` では意図が伝わらない。`validates email and domain and whitespace` のように複数の挙動を含むなら分け、望む API の使い方を示す。

### 修正例　空のメールアドレスを拒否する

```typescript
test('rejects empty email', async () => {
  expect((await submitForm({ email: '' })).error).toBe('Email required');
});
```

1. `npm test` で `FAIL: expected 'Email required', got undefined` を確認する。
2. `submitForm` の先頭に `if (!data.email?.trim()) return { error: 'Email required' };` を加える。
3. `npm test` で全件成功を確認し、必要なら共通の検証処理を抽出して再実行する。

完了前に、実害と検出方法、追加・変更した各テストの検出力、変更の最小性、境界条件とエラー、モックの必要性、全検査の結果と警告を点検する。

## 行き詰まったとき

| 問題 | 対処 |
|---|---|
| テスト方法が分からない | 望ましい API と検証式から書き、不明点は依頼者に尋ねる |
| テストが複雑すぎる | 設計・インターフェースを単純にする |
| 何もかもモックが必要 | 結合が強すぎる。依存性注入を使う |
| 準備が大きすぎる | 補助関数を抽出する。それでも複雑なら設計を見直す |
