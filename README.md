# ガジェログビルダー for Gemini CLI

ガジェログ編集部が提供する自作PC向けの拡張機能です。予算と使い方から構成を選び、メーカーの対応表で確認できた条件と、買う前に確かめたい点を分けて表示できます。

Search PC parts, check CPU, motherboard and RAM compatibility, and open budget-based builds in 3D. Results are in Japanese.

[3Dビルダー](https://builder.gadgelog.org/) ・ [AI連携ガイド](https://builder.gadgelog.org/ai/) ・ [ツール仕様](https://builder.gadgelog.org/tools.json) ・ [OpenAPI](https://builder.gadgelog.org/openapi.json)

## 15万円以内のゲーム用PCを試す

> 予算15万円でゲーム用PCを組みたい。必要なBIOS、メモリの対応状況と、ケースにGPUが収まるかを確認できる3Dリンクを教えて。

[この構成を3Dで開く](https://builder.gadgelog.org/#share-GB1-eyJwYXJ0cyI6eyJjcHUiOiJyNTcwMHgiLCJib2FyZCI6InR1ZmI1NTAiLCJyYW0iOiJrMzItMzIiLCJjYXNlIjoieHItdyIsIm9zIjoid2luMTFoIiwiZ3B1IjoicnR4MzA2MCIsInNzZCI6Im52My0xdCIsImNvb2xlciI6ImExMy0zNjB3IiwicHN1IjoiYTU1MGJuIn19)

登録例の見積もりは149,800円です。Ryzen 7 5700X、RTX 3060、メモリ32GBを組み合わせ、[マザーボードのCPU対応表](https://www.asus.com/supportonly/tuf%20gaming%20b550-plus/helpdesk_cpu/) からBIOS 2423以降が必要と分かります。個々の製品の出荷時BIOSは未確認です。3D画面の「相性チェック」でケース寸法とGPU長も比較できます。

## Gemini CLIへの導入

拡張機能とStreamable HTTPに対応したGemini CLIを使用します。ターミナルで次を実行し、配布元・接続先・権限を確認してからインストールしてください。

```sh
gemini extensions install https://github.com/matuhanu-collab/gadgelog-builder-gemini
gemini extensions list
```

[配布ZIP](https://builder.gadgelog.org/ai/gemini.zip) を使う場合は、展開したフォルダの親ディレクトリで次を実行します。導入方法はどちらか一方を選びます。

```sh
gemini extensions install ./gadgelog-builder-gemini
```

Gemini CLIを再起動し、`/extensions list` と `/mcp` で認識を確認します。拡張機能の削除には次のコマンドを使います。

```sh
gemini extensions uninstall gadgelog-builder-gemini
```

## MCPに直接接続する

接続先は [https://builder.gadgelog.org/mcp/](https://builder.gadgelog.org/mcp/) です。Streamable HTTPの読み取り専用サーバーで、ビルダーのAPIキーは不要です。拡張機能で接続済みの場合は同じサーバーを重複登録する必要はありません。

### OpenAI Codex

```sh
codex mcp add gadgelog-builder --url https://builder.gadgelog.org/mcp/
codex mcp list
```

### Claude Code

```sh
claude mcp add --transport http gadgelog-builder https://builder.gadgelog.org/mcp/
claude mcp list
```

### Gemini CLI

```sh
gemini mcp add --transport http gadgelog-builder https://builder.gadgelog.org/mcp/
gemini mcp list
```

### 拡張機能をローカルから追加する場合

[Codex版ZIP](https://builder.gadgelog.org/ai/codex.zip) は、展開後にフォルダの親ディレクトリからローカルの配布元とプラグインを追加します。展開したフォルダを残してください。

```sh
codex plugin marketplace add ./gadgelog-builder-codex
codex plugin add gadgelog-builder@gadgelog-builder-local
```

[Claude Code版ZIP](https://builder.gadgelog.org/ai/claude.zip) は、展開後にフォルダの親ディレクトリから次のように起動すると、そのセッションで使えます。

```sh
claude --plugin-dir ./gadgelog-builder-claude
```

各クライアントの公式資料と配布設定を照合しています。Codex、Claude Code、Gemini CLIのインストールから実際の会話までの一連の動作は未確認です。利用するバージョンや管理者の設定によっては使えない場合があります。

## 3つのツール

- `search_parts` で型番や部品種別を検索します。例は `{"category":"cpu","query":"9700X","limit":1}` です。取得した登録IDを部品種別と組み合わせます。
- `check_build` に `{"parts":{"cpu":"r9700x","board":"b850plus","ram":"k56-32"}}` を渡すと、CPU・マザーボード・メモリの対応条件と参照先が返ります。[ASUSのCPU対応表](https://www.asus.com/supportonly/tuf%20gaming%20b850-plus%20wifi/helpdesk_cpu/) と [Kingstonのメモリ対応表](https://www.kingston.com/jp/memory/search/model/110428/asus-tuf-gaming-b850-plus-wifi-motherboard) を個別に確認できます。
- `suggest_build` に `{"budget":150000,"use":"game"}` のように予算と用途を渡します。予算は5万〜500万円です。提案がない場合は `minimum_price` が条件に合う登録構成の最低額を示し、候補自体がないときは `null` です。

### 生成AIをPC上で動かす場合

> 予算40万円、専用VRAM 16GB以上でローカル生成AI用の構成を探して。専用VRAMとメインメモリは分けて教えて。

`{"budget":400000,"use":"ai","minVram":16}` の[3D構成例](https://builder.gadgelog.org/#share-GB1-eyJwYXJ0cyI6eyJjcHUiOiJyOTk1MHgiLCJib2FyZCI6ImI4NTBhIiwicmFtIjoiazU2LTY0IiwiY2FzZSI6InhyLXciLCJvcyI6IndpbjExaCIsImdwdSI6InJ0eDUwNzB0aSIsInNzZCI6Ijk5MHByby0xdCIsImNvb2xlciI6ImExMy0zNjB3IiwicHN1IjoiYTc1MGdsIn19)は、専用VRAM 16GB、メインメモリ64GB、見積もり389,800円です。ローカル生成AI用の `ai` はRTXとメインメモリ32GB以上の登録構成からVRAMを優先して選びます。必要なVRAMはモデルと設定によって変わります。クラウドで使うときは `cloud` を指定します。

### HTTP APIを試す

```sh
curl -sS https://builder.gadgelog.org/mcp/suggest_build.php \
  -H 'Content-Type: application/json' \
  -d '{"budget":150000,"use":"game"}'
```

## 確認範囲とデータの扱い

- `status` の対象はCPU・マザーボード・メモリです。規格の不一致は `incompatible`、対応情報の不足は `unverified`、未選択は `partial`、BIOSなどの条件付きは `conditional`、照合範囲で追加条件がない場合は `listed` です。個別の根拠は `checks` にあります。動作や取り付けは保証しません。
- GPU長、空冷クーラー高などは3D画面の「相性チェック」で確認できます。配線や取り付け時の干渉はメーカー資料でも確認してください。3Dはイメージで、実物と異なる場合があります。
- 金額は作成時点の登録データに基づく円単位の予算目安です。実売価格や在庫は購入先で確認してください。Web版にはAmazonの広告リンクがあります。
- 送信先はビルダーのMCPサーバーです。ツールに渡す検索条件・部品ID・予算などが送信されます。氏名、住所、認証情報は不要です。注文・支払い・公開・削除・保存の操作はできません。`builder_url` は選択した部品のIDを含み、リンクを知る人が開けます。

## クライアント公式資料

- [Gemini CLIの拡張機能](https://geminicli.com/docs/extensions/reference/) ・ [MCPサーバー](https://geminicli.com/docs/tools/mcp-server/)
- [CodexのMCP設定](https://developers.openai.com/codex/mcp) ・ [プラグイン](https://developers.openai.com/plugins/build/plugins) ・ [CLIリファレンス](https://developers.openai.com/codex/cli/reference)
- [Claude CodeのMCP設定](https://code.claude.com/docs/en/mcp) ・ [CLIリファレンス](https://code.claude.com/docs/en/cli-reference)
