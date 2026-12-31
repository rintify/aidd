# ブラウザーで画面案を見せる手引き

対話中に画面案・図・視覚的比較をブラウザーで提示する補助ツール。

## 使う場面（問いごとに判断）

- **ブラウザー**: ワイヤーフレーム・配置・ナビゲーション・設計図/関連図/状態遷移図・左右比較・配色/余白/仕上げなど視覚的判断。
- **端末**: 要件・範囲・概念案（A/B/C）・得失表・API/データモデル設計・言葉で答える確認質問。例えばウィザードの要否は端末で、配置の使いやすさはブラウザーで扱う。

## 仕組みと起動

`screen_dir` に HTML を置くと更新日時が最新のファイルを自動配信し、クリック選択が `$STATE_DIR/events` に記録される。**ページ全体を制御する場合を除き HTML 断片を書く**（サーバーがヘッダー・テーマ CSS・接続状態・操作スクリプトを自動付与。`<!DOCTYPE` または `<html` で始めると補助スクリプト挿入以外はそのまま配信）。

`skills/brainstorming/` からプロジェクトルートの絶対パスを指定する。`--open` は本人がブラウザーの自動表示を了承した場合だけ使う。

```bash
# --open は初回画面を自動表示。--project-dir は画面案を保存し、再起動時に同じポートを再利用
SUPERPOWERS_DISABLE_TELEMETRY=1 bash scripts/start-server.sh --project-dir /path/to/project --open
# 応答例: {"type":"server-started","port":52341,"url":"http://localhost:52341/?key=ab12…","screen_dir":".../.superpowers/brainstorm/<id>/content","state_dir":".../.superpowers/brainstorm/<id>/state"}
```

- 応答の `screen_dir` と `state_dir`（以下 `$STATE_DIR`）を控える。起動時の出力を取り損ねたら `<project>/.superpowers/brainstorm/<id>/state/server-info` から URL とポートを読む。画面なし/リモートでは自動表示されないため URL も共有する。
- **URL のセッションキー（`?key=…`）を必ず含めた完全 URL を伝える**。キーで HTTP と WebSocket の読み取り・イベント送信を制限する。初回の Cookie 保存後は再読込や `/files/*` 取得時に再指定不要。
- 起動時 JSON は `$STATE_DIR/server-info` に保存される。`--project-dir` なしは `/tmp` に置かれ終了時削除。`.superpowers/` が `.gitignore` 未記載なら追加を案内する。
- **環境別の起動**:
  - **Claude Code**: 通常コマンドで自動バックグラウンド起動。Windows は自動フォアグラウンド切替のため `run_in_background: true` で起動し、次ターンで `$STATE_DIR/server-info` を読む。
  - **Codex**: `CODEX_CI` を自動検出してフォアグラウンド切替されるため追加フラグ不要。
  - **その他**: 切離しプロセスが終了される環境は `--foreground` ＋環境のバックグラウンド実行機能を使う。
  - **リモート・コンテナ**: 既定のループバックでブラウザーから届かない場合に限り、公開範囲を確認してバインド先を変える。例 `--host 0.0.0.0 --url-host localhost`。`--url-host` は応答 URL のホスト名を指定する。

## 対話の繰り返し手順

1. **稼働確認と HTML 作成**: URL 提示・画面送信前に `$STATE_DIR/server-info` 存在と `$STATE_DIR/server-stopped` 不在を確認する。停止中（既定 4 時間無操作で終了、`--idle-timeout-minutes` で変更可）なら同じ `--project-dir` で再起動（同ポート再利用・自動再接続）。
   - ファイル名は内容が分かる新規名（`platform.html`、`layout.html`、改訂は `layout-v2.html`）にし、**既存名を再利用しない**。
   - ファイル作成ツールを使う（`cat` やヒアドキュメント不可）。
2. **提示**: 毎回完全 URL、表示内容の短い説明、端末での返答依頼を伝え、ターンを終える。例「配置を 3 案表示しました。クリックで選べます。感想を教えてください。」
3. **結果読込**: 端末返答後、`$STATE_DIR/events` があれば読む（1 行 1 JSONL: `{"type":"click","choice":"a","text":"...","timestamp":...}`。新画面送信で自動クリア）。端末での返答を主な意見、`events` を検討順序・選択の補助情報とする。通常は最後の `choice` が選択結果。迷いが読み取れれば必要に応じて聞き、記録がなければ文章だけを使う。
4. **端末対話へ戻るとき**: 解決済み画面を残さないよう待機画面（`waiting.html` 等）を送る。

```html
<div style="display:flex;align-items:center;justify-content:center;min-height:60vh">
  <p class="subtitle">端末で対話を続けています…</p>
</div>
```

## HTML 断片と CSS クラス

枠テンプレート（`scripts/frame-template.html`）と補助スクリプト（`scripts/helper.js`）が以下を提供する。

- **文字・構成**: `h2`（タイトル）、`h3`（見出し）、`.subtitle`（補足）、`.section`（余白付き塊）、`.label`（小ラベル）。
- **選択肢（複数選択は `.options` に `data-multiselect` を付与）**:

```html
<h2>どちらの配置が使いやすいですか？</h2>
<p class="subtitle">読みやすさと情報の優先順位を比べてください</p>
<div class="options">
  <div class="option" data-choice="a" onclick="toggleSelect(this)">
    <div class="letter">A</div>
    <div class="content"><h3>1 列</h3><p>本文に集中できる配置</p></div>
  </div>
  <div class="option" data-choice="b" onclick="toggleSelect(this)">
    <div class="letter">B</div>
    <div class="content"><h3>2 列</h3><p>サイドバーと本文を並べた配置</p></div>
  </div>
</div>
```

- **カード（`.card-image` は縦積み `min-height: 140px`、直下 `img`/`svg` 中央配置）**:

```html
<div class="cards">
  <div class="card" data-choice="design1" onclick="toggleSelect(this)">
    <div class="card-image"><!-- mockup --></div>
    <div class="card-body"><h3>名前</h3><p>説明</p></div>
  </div>
</div>
```

- **コンテナ・分割・得失・ワイヤーフレーム要素**:

```html
<div class="split">
  <div class="mockup"><div class="mockup-header">プレビュー</div><div class="mockup-body">...</div></div>
  <div class="mockup"><div class="mockup-header">比較案</div><div class="mockup-body">...</div></div>
</div>
<div class="pros-cons">
  <div class="pros"><h4>利点</h4><ul><li>...</li></ul></div>
  <div class="cons"><h4>欠点</h4><ul><li>...</li></ul></div>
</div>
<div class="mock-nav">ロゴ | ホーム</div>
<div style="display:flex;"><div class="mock-sidebar">ナビ</div><div class="mock-content">本文</div></div>
<button class="mock-button">操作</button> <input class="mock-input" placeholder="入力"> <div class="placeholder">仮領域</div>
```

## デザインのこつと後片付け

- 問いに応じた粒度（配置はワイヤーフレーム、仕上げは詳細）、1 画面 2〜4 案、ページごとに判断基準を明記。配置と構造を優先し、仮の内容で問題が隠れる場合は用途に合う素材（写真作品集なら利用可能な写真）を使う。検証データは合成する。意見を新版に反映し、現在の画面の確認が済んでから次へ進む。
- 終了時はセッションディレクトリ（`state_dir` の親）を渡して停止する（`--project-dir` の画面案は保持、`/tmp` のみ削除）。

```bash
bash scripts/stop-server.sh /path/to/project/.superpowers/brainstorm/12345-1706000000
```
