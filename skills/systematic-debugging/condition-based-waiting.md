# 条件に基づいて待機する

## 概要

不安定なテストは決め打ちの待ち時間で処理の長さを推測していることが多い。競合が発生し、高速な機械では成功しても高負荷時や CI では失敗する。

**原則。** 所要時間を推測せず、本当に必要な条件が成立するまで待つ。

## 使う場面

```dot
digraph when_to_use {
    "テストに setTimeout や sleep があるか" [shape=diamond];
    "時間そのものをテストするか" [shape=diamond];
    "時間指定の理由を記録" [shape=box];
    "条件による待機を使う" [shape=box];

    "テストに setTimeout や sleep があるか" -> "時間そのものをテストするか" [label="はい"];
    "時間そのものをテストするか" -> "時間指定の理由を記録" [label="はい"];
    "時間そのものをテストするか" -> "条件による待機を使う" [label="いいえ"];
}
```

**適用する場合**

- `setTimeout`、`sleep`、`time.sleep()` など任意の待ち時間がある
- ときどき通り、高負荷で失敗する
- 並列実行時にタイムアウトする
- 非同期操作の完了を待っている

**適用しない場合**

- デバウンスやスロットリングの間隔など、実際の時間に関する挙動を試験するとき
- 任意の待ち時間を使うなら理由を必ず記録する

## 基本形

```typescript
// ❌ BEFORE: Guessing at timing
await new Promise(r => setTimeout(r, 50));
const result = getResult();
expect(result).toBeDefined();

// ✅ AFTER: Waiting for condition
await waitFor(() => getResult() !== undefined);
const result = getResult();
expect(result).toBeDefined();
```

## 早見表

| 場面 | 書き方 |
|---|---|
| イベントを待つ | `waitFor(() => events.find(e => e.type === 'DONE'))` |
| 状態を待つ | `waitFor(() => machine.state === 'ready')` |
| 件数を待つ | `waitFor(() => items.length >= 5)` |
| ファイルを待つ | `waitFor(() => fs.existsSync(path))` |
| 複合条件 | `waitFor(() => obj.ready && obj.value > 10)` |

## 実装

汎用的なポーリング関数。

```typescript
async function waitFor<T>(
  condition: () => T | undefined | null | false,
  description = 'condition',
  timeoutMs = 5000
): Promise<T> {
  const startTime = Date.now();

  while (true) {
    const result = condition();
    if (result) return result;

    if (Date.now() - startTime > timeoutMs) {
      throw new Error(`Timeout waiting for ${description} after ${timeoutMs}ms`);
    }

    await new Promise(r => setTimeout(r, 10)); // Poll every 10ms
  }
}
```

実際の調査で使われた用途別の補助関数（`waitForEvent`、`waitForEventCount`、`waitForEventMatch`）を含む完全な実装は同じディレクトリの [condition-based-waiting-example.ts](condition-based-waiting-example.ts) を参照する。

## よくある誤り

- **頻度が高すぎる。** `setTimeout(check, 1)` は CPU を浪費する。10 ミリ秒ごとに確認する。
- **タイムアウトがない。** 条件が成立しなければ無限に続く。明確なエラーを伴う期限を必ず設ける。
- **古いデータ。** ループ前に状態をキャッシュしている。ループ中にゲッターを呼んで最新の値を取る。

## 時間を指定して待つのが正しい場合

```typescript
// Tool ticks every 100ms - need 2 ticks to verify partial output
await waitForEvent(manager, 'TOOL_STARTED'); // First: wait for condition
await new Promise(r => setTimeout(r, 200));   // Then: wait for timed behavior
// 200ms = 2 ticks at 100ms intervals - documented and justified
```

**必要な条件**

1. まずきっかけとなる条件の成立を待つ
2. 推測を避け、既知の時間に基づく
3. なぜ必要かコメントで説明する

## 実際の効果

上流の 2025 年 10 月 3 日の調査例。

- 3 ファイルにまたがる不安定なテストを 15 件修正
- 成功率が 60% から 100% に向上
- 実行が 40% 高速化
- 競合状態が解消
