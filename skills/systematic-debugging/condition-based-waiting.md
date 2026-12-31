# 条件に基づいて待機する

**所要時間を推測せず、必要な条件が成立するまで待つ。** `setTimeout` / `sleep` による決め打ち待機は高負荷や並列実行で競合しテストを不安定にする。

## 適用判断

- **適用する**: `setTimeout`・`sleep`・`time.sleep()` で非同期完了を待っている、高負荷や並列実行で不安定になるテスト。
- **適用しない**: デバウンスやスロットリングなど時間経過そのものの挙動を検証するとき。この場合も「1. 起点条件を待つ → 2. 仕様上の既知時間だけ待つ → 3. 根拠をコメントに明記」を守る。

## 基本形と早見表

```typescript
// ❌ BEFORE: await new Promise(r => setTimeout(r, 50));
// ✅ AFTER:
await waitFor(() => getResult() !== undefined);
expect(getResult()).toBeDefined();
```

| 待ち対象 | 例 |
|---|---|
| イベント | `waitFor(() => events.find(e => e.type === 'DONE'))` |
| 状態 | `waitFor(() => machine.state === 'ready')` |
| 件数 | `waitFor(() => items.length >= 5)` |
| ファイル | `waitFor(() => fs.existsSync(path))` |
| 複合条件 | `waitFor(() => obj.ready && obj.value > 10)` |

## 汎用ポーリング実装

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
    await new Promise(r => setTimeout(r, 10)); // 10ms 間隔
  }
}
```

イベント用の補助関数例（`waitForEvent` / `waitForEventCount` / `waitForEventMatch`）は同ディレクトリの `condition-based-waiting-example.ts` を参照する。

時間自体を検証する例では、開始イベントを確認してから 100ms 周期の出力を 2 回分待つ。

```typescript
await waitForEvent(manager, threadId, 'TOOL_STARTED');
await new Promise(r => setTimeout(r, 200)); // 100ms × 2 回で途中出力を確認
```

## よくある誤り

- **1ms ポーリング**: CPU を浪費する。10ms 間隔にする。
- **タイムアウト未設定**: 無限待機になる。必ず期限と明確なエラーを付ける。
- **ループ外での値キャッシュ**: 常にループ内で最新の状態を取得する。

上流の調査例（2025-10-03）では 3 ファイルの不安定なテスト 15 件で競合が解消し、成功率は 60% から 100% に向上、実行は 40% 高速化した。
