# Eki Divination(易占いアプリ)

EVEN Realities G2 用の易占いアプリ。質問のカテゴリを選ぶと、三コイン法でランダムに卦を立て、ChatGPT が卦名と日本語の助言を返してくれます。

![Eki Divination on G2](eki-cover.png)

## 特徴

- **5 つの相談カテゴリ** — 今日の運勢 / 仕事・キャリア / 人間関係・恋愛 / 健康 / 自由に占う
- **本式の三コイン法** — 老陽(1/8)・少陽(3/8)・少陰(3/8)・老陰(1/8)で 64 卦をランダム生成
- **動爻に対応** — 老陽・老陰は「動爻」として AI 解釈に反映
- **卦の HUD 可視化** — 6 本の爻を ASCII で表示、動爻に `●` マーク
- **2.5秒のアンチシペーション演出** — 「心を静かに...」で気持ちを整える
- **ChatGPT による解釈** — 卦の名前 + 相談内容に沿った今日の助言を日本語で
- **ハンズフリー操作** — リスト選択もタップだけ

## アーキテクチャ

```
┌─────────────────────────┐        ┌─────────────────────┐        ┌───────────┐
│ G2 HUD                  │  BLE   │ スマホ WebView      │ HTTPS  │ OpenAI    │
│ (576×288 4-bit grey)   │ ←────→ │ (Even Realities)    │ ←────→ │ ChatGPT   │
│                         │        │ 卦生成 + リクエスト │ via    │ gpt-4o-   │
│ ・カテゴリ選択リスト    │        │                     │ Proxy  │   mini    │
│ ・卦表示                │        │                     │        │           │
│ ・AI解釈表示            │        │                     │        │           │
└─────────────────────────┘        └─────────────────────┘        └───────────┘
                                              ↓
                                  ┌──────────────────────┐
                                  │ Spark 上のプロキシ    │
                                  │ proxy/server.js      │
                                  │ port 4080            │
                                  │ OpenAI API キー保持   │
                                  └──────────────────────┘
```

**重要**: 本アプリは ChatGPT を使うため、別途プロキシサーバ(`~/EVEN_G2/proxy/server.js`)が稼働している必要があります。

## プロジェクト構成

```
EVEN_G2_eki/
├── README.md                        ← このファイル
├── app.json                         ← Even Hub マニフェスト
├── package.json
├── tsconfig.json
├── vite.config.ts
├── index.html
├── src/
│   └── main.ts                      ← アプリロジック
├── eki.ehpk                         ← パッケージ済み配布物
├── eki-icon-24.png                  ← App icon (24×24 mono、「易」)
├── eki-cover.png                    ← Store cover (576×288)
├── eki-screenshot-1-list.png        ← カテゴリリスト画面
├── eki-screenshot-2-anticipate.png  ← 「心を静かに...」画面
└── eki-screenshot-3-result.png      ← 卦表示 + AI解釈
```

## 操作(G2)

| 画面 | ジェスチャー | 動作 |
|---|---|---|
| カテゴリリスト | スワイプ ↑↓ | カーソル移動 |
| カテゴリリスト | シングルタップ | 選択 → 卦立て開始 |
| 待機(2.5秒) | — | 「心を静かに...」表示、自動進行 |
| AI問い合わせ中 | — | 卦表示 + 「AIに問いかけ中...」 |
| 解釈表示 | シングルタップ | リストに戻る |
| 解釈表示 | スワイプ ↓ | 終了ダイアログ |
| 任意 | ダブルタップ | 終了ダイアログ |

## 三コイン法ロジック

```ts
// 1 本の爻 = 3 回のコイン投げ
// 各コイン: 表=3, 裏=2
// 合計値で爻の種類が決まる:
sum === 6  → 老陰 (動爻、陰 → 陽に変化)
sum === 7  → 少陽 (安定、陽)
sum === 8  → 少陰 (安定、陰)
sum === 9  → 老陽 (動爻、陽 → 陰に変化)

// 確率: 老陰 1/8、少陽 3/8、少陰 3/8、老陽 1/8
```

これを 6 回繰り返して 1 つの卦(6 本の爻)が完成します。

## AI プロンプト

```
易占い。卦の構成(下から上)は 初爻=陽、二爻=陰(動)、...。
「(動)」は動爻。相談内容は「仕事・キャリア」。
本卦の名前を最初に示し、動爻があれば之卦(変爻後)の名前も示し、
相談内容に沿った今日の助言を80字以内で簡潔に日本語で。
```

GPT が卦の知識を持っているため、卦の番号-名前のマッピングをアプリ側で持つ必要なし。プロンプトに 6 爻パターンを渡せばモデルが識別 + 解釈してくれます。

## 開発

### 前提

- Node.js v20 LTS 以上
- 同じ tailnet 上の Spark でプロキシ稼働

### セットアップ

```bash
cd ~/EVEN_G2_eki
npm install
```

### ビルド & パッケージ

```bash
npm run build
npx evenhub pack app.json dist -o eki.ehpk
```

### プロキシ起動(必須)

Eki は LLM を呼び出すため、別途プロキシが必要です。プロキシは `~/EVEN_G2/proxy/server.js` で、バックエンドを環境変数で切り替えられます。

**A. ローカル LLM (Ollama / 既定・推奨)** — API 課金不要。要 Ollama 稼働:

```bash
cd ~/EVEN_G2
LLM_BACKEND=ollama OLLAMA_MODEL=qwen2.5:14b \
  setsid nohup node proxy/server.js > /tmp/gpt-proxy.log 2>&1 < /dev/null &
tail -3 /tmp/gpt-proxy.log
# 期待: "proxy listening on :4080, backend=ollama, model=qwen2.5:14b, ..."
```

**B. OpenAI (ChatGPT)** — 有効な API キーが必要:

```bash
cd ~/EVEN_G2
LLM_BACKEND=openai OPENAI_API_KEY='sk-...' \
  setsid nohup node proxy/server.js > /tmp/gpt-proxy.log 2>&1 < /dev/null &
tail -3 /tmp/gpt-proxy.log
# 期待: "proxy listening on :4080, backend=openai, model=gpt-4o-mini, ..."
```

主な環境変数: `LLM_BACKEND`(ollama|openai) / `OLLAMA_MODEL` / `OLLAMA_URL`(既定 http://localhost:11434) / `OPENAI_MODEL` / `UPSTREAM_TIMEOUT_MS`(既定 90000)。

確認:
```bash
pgrep -af "node proxy/server.js"
```

## デプロイ(個人開発用 Private build)

1. https://hub.evenrealities.com/hub にログイン
2. **Create a new project** または既存の Eki Divination の Private builds に追加
3. `eki.ehpk` をアップロード
4. ⛔ **`Submit` / `Publish to hub` / `Select build` は押さない**
5. スマホの Even Realities アプリ → 開発者タブ → Eki Divination が出現
6. タップで起動

## 設定(プロキシのホスト)

プロキシのアドレスはソース内のプレースホルダになっています。自分の環境に合わせて以下を**実際のホスト/IP に置き換えてからビルド**してください(公開リポジトリに内部アドレスを残さないための措置):

| 箇所 | プレースホルダ | 置き換える値 |
|---|---|---|
| [src/main.ts](src/main.ts) `PROXY_URL` | `PROXY_HOST` | プロキシのホスト(例: Tailscale/LAN の IP やホスト名) |
| [app.json](app.json) `whitelist` | `PROXY_HOST` / `PROXY_HOST_LAN` | 同上(リモート用/LAN 用) |

## ネットワーク要件

| URL | 用途 |
|---|---|
| `http://PROXY_HOST:4080/api/chat` | リモート(例: Tailscale)経由のプロキシ(本番) |
| `http://PROXY_HOST_LAN:4080/api/chat` | LAN 経由(同一 Wi-Fi 環境のみ) |

スマホはプロキシのホストに到達できるネットワーク(例: Tailscale)に接続している必要があります。

## ライフサイクル処理

| イベント | 値 | 処理 |
|---|---|---|
| FOREGROUND_ENTER | 4 | 再描画 |
| FOREGROUND_EXIT | 5 | no-op(タイマー類なし) |
| ABNORMAL_EXIT | 6 | no-op |
| SYSTEM_EXIT | 7 | no-op |

入力イベントは `sysEvent` と `textEvent` の両方を受けて両系統に対応。

## 公開申請(Submit)について

公開審査に出すには Even Hub の Submission Guidelines を満たす必要があります:

- **min_sdk_version** 0.0.10 以上 ✓
- **permissions** 説明文付き ✓
- **Network whitelist** にプロキシ URL が含まれる ✓
- **Privacy and terms** に第三者(OpenAI)送信の旨明記 — 要追加
- **Icon foreground + background** の両方供給 — 要追加生成かも
- **Screenshots はシミュレータでの実機キャプチャ**が推奨 — 現状の PIL 生成モックは要差替えの可能性
- **Root double-tap** で `shutDownPageContainer(1)` を呼ぶ ✓

公式チェックリスト: https://hub.evenrealities.com/docs/reference/app-submission

ただし本アプリは **占い** という性質上、Even Hub の Content & Safety 規定の「No medical diagnosis, financial advice」に近接する可能性。占い結果は「娯楽目的」であることを明記すれば通る見込み。

## 将来の拡張アイデア

- **占い履歴の保存** — bridge.setLocalStorage で過去の卦と解釈を記録、スワイプで遡れる
- **同一質問のクールダウン** — 同じカテゴリは 1 日 1 回までなど(易占いの伝統的作法)
- **オフライン辞書モード** — 64 卦の標準解釈を事前生成 → AI 不要のフォールバック
- **タロットモード** — 78 枚のタロット占いを追加(Eki と同じUIで)
- **詳細な動爻解釈** — 各動爻の爻辞も含めた詳しい解釈
- **質問入力欄** — スマホ側でフリーテキスト質問を投げる
- **音声入力** — マイクで質問を喋る(Whisper 連携)

## トラブルシュート

### 「取得中…」のまま止まる

プロキシが落ちている、またはスマホからプロキシに届いていない可能性。
1. `pgrep -af "node proxy/server.js"` でプロキシ稼働確認
2. スマホブラウザで `http://PROXY_HOST:4080/api/chat` を開いて応答確認
3. プロキシのホストに到達できるネットワーク(例: Tailscale)がスマホで ON か確認

### 卦が毎回同じになる

ブラウザの `Math.random()` が問題になることは稀。むしろ AI が毎回似た解釈を返すケースは、プロンプトの動爻情報を見落としている可能性。プロンプトの `linesToPromptDesc()` 出力を console.log で確認。

### スマホアプリに表示されない

Daily Routine と同じく、Submit を誤って押した場合は project broken state になる可能性。`package_id` を `eki2` 等にして新規プロジェクトとして上げ直し。

## ライセンス

[MIT License](LICENSE) © 2026 tenyyprn

## 関連

- [Even Hub Developer Documentation](https://hub.evenrealities.com/docs/getting-started/overview)
- [`@evenrealities/even_hub_sdk` on npm](https://www.npmjs.com/package/@evenrealities/even_hub_sdk)
- [I Ching - Wikipedia](https://ja.wikipedia.org/wiki/%E6%98%93%E7%B5%8C)
- [Even Realities Community Discord](https://discord.gg/Y4jHMCU4sv)
# even_g2_eki
