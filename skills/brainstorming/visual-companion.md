# ブラウザーで画面案を見せる手引き

対話中に画面案、図、選択肢をブラウザーで見せるための補助ツール。

## 使う場面

セッション全体で決めず、問いごとに判断する。**読むより見たほうが相手に伝わるか。**

**ブラウザーを使うもの**は、内容自体が視覚的なもの。

- **UI の画面案**　ワイヤーフレーム、配置、ナビゲーション構造、部品のデザイン
- **設計図**　システムの構成要素、データの流れ、関連図
- **左右に並べた比較**　二つの配置、配色、デザインの方向性の比較
- **仕上げ**　見た目や操作感、余白、視覚的な優先順位
- **位置関係**　状態遷移、フローチャート、エンティティ間の関係を図にしたもの

**端末を使うもの**は、文章や表で扱うもの。

- **要件と範囲**　「X の意味は？」「対象に含まれる機能は？」
- **概念上の A・B・C 案**　言葉で説明した方法からの選択
- **得失の一覧**　利点と欠点、比較表
- **技術上の判断**　API 設計、データモデル、設計方針の選択
- **確認質問**　見た目の好みではなく言葉で答えるもの全般

UI についての問いでも視覚的な判断とは限らない。「どんなウィザードが必要ですか」は概念の話なので端末へ。「この中で使いやすそうなウィザードの配置はどれですか」はブラウザーへ。

## 仕組み

サーバーはディレクトリ内の HTML を監視し、一番新しいファイルをブラウザーに配信する。`screen_dir` に HTML を書くと相手がブラウザーで見てクリックで選択できる。選択は `state_dir/events` に記録されるので次のターンで読む。

**HTML 断片と完全な文書。** ファイルが `<!DOCTYPE` または `<html` で始まると、補助スクリプトを挿入する以外はそのまま配信される。その他の場合はサーバーが自動で枠に入れ、ヘッダー、テーマ CSS、接続状態、操作に必要な仕組みを追加する。**通常は断片を書く。** 全ページを自分で制御する必要がある場合だけ完全な文書を書く。

## セッションを開始する

```bash
# Start AFTER the user approves the companion. --open auto-opens their browser on
# the first screen; --project-dir persists mockups and enables same-port restart.
bash scripts/start-server.sh --project-dir /path/to/project --open

# Returns: {"type":"server-started","port":52341,
#           "url":"http://localhost:52341/?key=ab12…",
#           "screen_dir":"/path/to/project/.superpowers/brainstorm/12345-1706000000/content",
#           "state_dir":"/path/to/project/.superpowers/brainstorm/12345-1706000000/state"}
```

応答の `screen_dir` と `state_dir` を控える。`--open` は本人がブラウザー表示を了承した場合に使う。最初の画面を送ると自動的に開くので、相手に開くよう頼む必要はない。ただし画面のない環境やリモートでは自動で開かないため、予備として URL も共有する。

**URL にはセッションキー（`?key=…`）が含まれる。** キーがない要求は拒否される。本人には `url` フィールドの URL を**完全な形で**伝える。クエリを除いたり `http://host:port` だけにしない。キーは HTTP と WebSocket のアクセスを制御し、無関係なタブやネットワーク上の別の機械から画面を読まれたりイベントを送られたりするのを防ぐ。初回読み込み後は Cookie にキーが保存され、再読み込みや `/files/*` の取得で再指定する必要はない。

**接続情報の場所。** 起動時の JSON は `$STATE_DIR/server-info` に書かれる。バックグラウンドで標準出力を取り損ねたらそこから URL とポートを読む。`--project-dir` を使う場合は `<project>/.superpowers/brainstorm/` の中にセッションのディレクトリがある。

**注意。** `--project-dir` にプロジェクトのルートを渡すと、画面案が `.superpowers/brainstorm/` に残り、再起動後も使える。指定がない場合は `/tmp` に入り、終了時に片付けられる。`.superpowers/` がまだ `.gitignore` に入っていない場合は追加するよう知らせる。

**環境別の起動方法**

**Claude Code**

```bash
# Default mode works — the script backgrounds the server itself.
bash scripts/start-server.sh --project-dir /path/to/project --open
```

Windows では自動検出してフォアグラウンド実行に切り替わり、呼び出しが戻らなくなる。Bash ツールに `run_in_background: true` を指定してターンをまたいで動かし、次のターンで `$STATE_DIR/server-info` から URL とポートを得る。

**Codex**

```bash
# Codex reaps background processes. The script auto-detects CODEX_CI and
# switches to foreground mode. Run it normally — no extra flags needed.
bash scripts/start-server.sh --project-dir /path/to/project --open
```

**Gemini CLI**

```bash
# Use --foreground and set is_background: true on your shell tool call
# so the process survives across turns
bash scripts/start-server.sh --project-dir /path/to/project --open --foreground
```

**Copilot CLI**

```bash
# Start it with Copilot CLI's non-blocking/background shell mechanism so the
# server survives across turns. Keep --foreground so the harness, not the
# script, owns backgrounding. The launcher is a .sh, so invoke it via bash
# (on Windows, call Git Bash's bash.exe from the PowerShell tool).
bash scripts/start-server.sh --project-dir /path/to/project --open --foreground
```

**Cursor**

```bash
# Cursor reaps detached processes. The script auto-detects Cursor and switches
# to foreground mode. Set block_until_ms: 0 on the Shell tool call so the
# server survives across turns, then read <project>/.superpowers/brainstorm/<session>/state/server-info
# on the next turn (or capture server-started JSON if already emitted) for url, screen_dir, and state_dir.
bash scripts/start-server.sh --project-dir /path/to/project --open
```

**その他の環境。** ターンが変わってもサーバーをバックグラウンドで動かし続ける必要がある。切り離したプロセスが終了させられる環境なら、`--foreground` を付け、環境のバックグラウンド実行機能で起動する。

リモートやコンテナでブラウザーから URL に届かない場合、公開範囲を確認したうえでループバック以外のアドレスにバインドする。

```bash
bash scripts/start-server.sh \
  --project-dir /path/to/project \
  --host 0.0.0.0 \
  --url-host localhost
```

`--url-host` は応答 JSON の URL に出すホスト名を指定する。

## 繰り返しの手順

1. **サーバーの稼働を確認し、`screen_dir` の新しいファイルに HTML を書く。**
   - **URL を伝える前と画面を送る前に必ず確認する。** `$STATE_DIR/server-info` があり `$STATE_DIR/server-stopped` がないことを確認する。停止していたら**同じ `--project-dir`** で `start-server.sh` を実行し直す。同じポートを再利用するので、開いたタブは自動再接続される。停止中は一時停止の表示が重なり、新しい URL を送り直す必要はない。既定で 4 時間操作がないと終了する。`--idle-timeout-minutes` で調整できる。
   - `platform.html`、`visual-style.html`、`layout.html` など内容が分かる名前にする。
   - **名前を再利用しない。** 画面ごとに新規ファイルを使う。
   - ファイル作成ツールを使う。端末に余分な出力が流れる `cat` やヒアドキュメントは使わない。
   - サーバーが自動的に最新ファイルを配信する。

2. **相手に何が見えるかを伝えてターンを終える。**
   - 最初だけでなく毎回 URL を示す。
   - 「トップページの配置を 3 案表示しています」など、画面の内容を短く伝える。
   - 端末での返答を求める。「見た感想を教えてください。気になる案があればクリックで選べます。」

3. **次のターンで**端末での返答を受けた後に行う。
   - `$STATE_DIR/events` があれば読む。クリックや選択の記録が一行ごとの JSON で入っている。
   - 端末で受け取った文章と合わせて全体を把握する。
   - 端末のメッセージを主な意見として扱い、`state_dir/events` は構造化された操作情報として使う。

4. **再調整か次の問いへ。** 意見に応じて今の画面を変える場合は `layout-v2.html` などを新規作成する。今の段階の確認が済んでから次へ進む。

5. **端末の対話に戻るときは前の表示を消す。** 追加質問や得失の検討など、次の工程にブラウザーが要らない場合は待機画面を送る。

   ```html
   <!-- ファイル名は waiting.html、waiting-2.html など -->
   <div style="display:flex;align-items:center;justify-content:center;min-height:60vh">
     <p class="subtitle">端末で対話を続けています…</p>
   </div>
   ```

   話題が進んでも解決済みの選択肢が見え続けるのを防ぐ。次に見た目を決めるときは通常どおり新しいファイルを送る。

6. 完了まで繰り返す。

## HTML 断片を書く

ページに入る内容だけを書く。サーバーが自動的に枠（ヘッダー、テーマ CSS、接続状態、操作の仕組み）に入れる。

**最小例**

```html
<h2>どちらの配置が使いやすいですか？</h2>
<p class="subtitle">読みやすさと情報の優先順位を比べてください</p>

<div class="options">
  <div class="option" data-choice="a" onclick="toggleSelect(this)">
    <div class="letter">A</div>
    <div class="content">
      <h3>1 列</h3>
      <p>本文に集中できる配置</p>
    </div>
  </div>
  <div class="option" data-choice="b" onclick="toggleSelect(this)">
    <div class="letter">B</div>
    <div class="content">
      <h3>2 列</h3>
      <p>サイドバーと本文を並べた配置</p>
    </div>
  </div>
</div>
```

これで足りる。`<html>`、CSS、`<script>` はすべてサーバーが用意する。

## 利用可能な CSS クラス

枠のテンプレートには次のクラスが用意されている。

### 選択肢（A・B・C）

```html
<div class="options">
  <div class="option" data-choice="a" onclick="toggleSelect(this)">
    <div class="letter">A</div>
    <div class="content">
      <h3>タイトル</h3>
      <p>説明</p>
    </div>
  </div>
</div>
```

**複数選択。** コンテナに `data-multiselect` を付けると複数の選択肢を選べる。クリックのたびに項目の選択表示が切り替わる。

```html
<div class="options" data-multiselect>
  <!-- same option markup — users can select/deselect multiple -->
</div>
```

### カード（デザイン案）

```html
<div class="cards">
  <div class="card" data-choice="design1" onclick="toggleSelect(this)">
    <div class="card-image"><!-- mockup content --></div>
    <div class="card-body">
      <h3>名前</h3>
      <p>説明</p>
    </div>
  </div>
</div>
```

`.card-image` は子要素を縦に積む（`min-height: 140px`）。`.mock-nav` と `.mock-content` のように複数の部分があっても横で切れず、直下の `img` と `svg` は中央に配置される。

### 画面案のコンテナ

```html
<div class="mockup">
  <div class="mockup-header">プレビュー　ダッシュボードの配置</div>
  <div class="mockup-body"><!-- your mockup HTML --></div>
</div>
```

### 分割表示（左右に並べる）

```html
<div class="split">
  <div class="mockup"><!-- left --></div>
  <div class="mockup"><!-- right --></div>
</div>
```

### 利点と欠点

```html
<div class="pros-cons">
  <div class="pros"><h4>利点</h4><ul><li>メリット</li></ul></div>
  <div class="cons"><h4>欠点</h4><ul><li>デメリット</li></ul></div>
</div>
```

### ワイヤーフレームを組み立てる要素

```html
<div class="mock-nav">ロゴ | ホーム | 概要 | お問い合わせ</div>
<div style="display: flex;">
  <div class="mock-sidebar">ナビゲーション</div>
  <div class="mock-content">本文</div>
</div>
<button class="mock-button">操作ボタン</button>
<input class="mock-input" placeholder="入力欄">
<div class="placeholder">仮の領域</div>
```

### 文字とセクション

- `h2`　ページのタイトル
- `h3`　セクション見出し
- `.subtitle`　タイトル下の補足
- `.section`　下に余白を持つ内容のまとまり
- `.label`　小さな大文字のラベル

## ブラウザーイベントの形式

選択肢をクリックすると `$STATE_DIR/events` に一行一つの JSON オブジェクトで記録される。新しい画面を送ると自動的に空になる。

```jsonl
{"type":"click","choice":"a","text":"Option A - Simple Layout","timestamp":1706000101}
{"type":"click","choice":"c","text":"Option C - Complex Grid","timestamp":1706000108}
{"type":"click","choice":"b","text":"Option B - Hybrid","timestamp":1706000115}
```

全イベントから相手が検討した順序を追える。決めるまでに複数の候補をクリックすることもある。通常は最後の `choice` が最終選択だが、操作の流れから迷いや好みが見え、尋ねる価値があることもある。

`$STATE_DIR/events` がなければブラウザー上の操作はなかった。端末の文章だけを使う。

## デザインのこつ

- **問いに応じて作り込みを変える。** 配置の検討ならワイヤーフレーム、仕上がりの確認なら細部まで作る。
- **各ページで何を決めるか説明する。** 「選んでください」だけで済ませず「より専門的に見える配置はどれですか」など。
- **先に進む前に反映する。** 現在の画面への意見があれば新しい版を書く。
- 一画面の候補は **2〜4 案まで**にする。
- **実物の内容が重要なら実物を使う。** 例えば写真作品集では Unsplash などの写真を使う。仮の内容ではデザイン上の問題が隠れる。
- **画面案は単純に。** ピクセル単位の完成度より配置と構造に集中する。

## ファイル名

- 意味のある名前にする。例は `platform.html`、`visual-style.html`、`layout.html`。
- ファイル名は再利用せず、各画面を新規ファイルにする。
- 反復時は `layout-v2.html`、`layout-v3.html` のように版を付ける。
- サーバーは更新日時が一番新しいファイルを配信する。

## 後片付け

```bash
# Pass the session directory (the parent of state_dir from server-info):
bash scripts/stop-server.sh /path/to/project/.superpowers/brainstorm/12345-1706000000
```

`--project-dir` のセッションでは `.superpowers/brainstorm/` に画面案が残り、後から参照できる。停止時に削除されるのは `/tmp` のセッションだけ。

## 参照先

- 枠のテンプレート（CSS の参照先）　[scripts/frame-template.html](scripts/frame-template.html)
- クライアント側の補助スクリプト　[scripts/helper.js](scripts/helper.js)
