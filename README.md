# ガジェログビルダー for Gemini CLI

ガジェログ編集部が提供する自作PC向けの拡張機能です。予算と使い方から構成を選び、メーカーの対応表で確認できた条件と、買う前に確かめたい点を分けて表示できます。

Version 1.2.0 supports owned parts. Set a budget for new purchases, check the complete build and open it in 3D. Results are in Japanese.

[3Dビルダー](https://builder.gadgelog.org/) ・ [AI連携ガイド](https://builder.gadgelog.org/ai/) ・ [ツール仕様](https://builder.gadgelog.org/tools.json) ・ [OpenAPI](https://builder.gadgelog.org/openapi.json)

## 手持ちのSSD 2本を流用する

Samsung 9100 PRO 8TBとWD_BLACK SN850X 8TBを既に持っています。残りのパーツを100万円以内でそろえてゲーム用PCを組みたいです。

`search_parts` に `{"category":"ssd","query":"MZ-VAP8T0B"}` と `{"category":"ssd","query":"WDS800T2X0E"}` を別々に渡します。`match` が `exact` のときだけ `exact_id` と型番・容量・枚数を照合します。候補が複数、未登録、型番違いの場合は利用者に確認します。

`suggest_build` には `{"budget":1000000,"use":"game","owned":{"ssd":"9100pro-8t","ssd2":"sn850x-8000"}}` を渡します。`owned` は手持ち品を固定するスロットと登録IDの組です。同じSSDを2本持っている場合は `{"owned":{"ssd":"sn850x-8000","ssd2":"sn850x-8000"}}` のように2つのスロットで同じIDを指定できます。`check_build` は `{"owned":{"ssd":"9100pro-8t","ssd2":"sn850x-8000"},"budget":1000000}` で手持ちだけを、`parts` を追加すると他の部品も含めて再確認できます。同じスロットに別のIDを指定すると入力エラーになります。

#### 回答例

手持ちのSSD 2本を含む構成です。新規購入は811,460円で、予算100万円から188,540円残ります。手持ちの参考額は658,600円、構成全体の参考額は1,470,060円です。

[3Dで確認・購入リストを見る](https://builder.gadgelog.org/#share-GB1-eyJwYXJ0cyI6eyJzc2QiOiI5MTAwcHJvLTh0Iiwic3NkMiI6InNuODUweC04MDAwIiwiY3B1Ijoicjk5NTB4M2QyIiwiYm9hcmQiOiJiODUwYSIsInJhbSI6ImtmNTYtNjQiLCJjYXNlIjoibm9ydGh4bC13Iiwib3MiOiJ3aW4xMWgiLCJncHUiOiJydHg1MDgwIiwiY29vbGVyIjoiYTEzLTM2MHciLCJwc3UiOiJhMTAwMGdsIn0sIm93bmVkIjpbInNzZCIsInNzZDIiXSwiYnVkZ2V0IjoxMDAwMDAwfQ)。CPU・マザーボード・メモリの判定は `conditional` です。

- CPUは [AMD Ryzen 9 9950X3D2 Dual Edition](https://www.amd.com/en/products/processors/desktops/ryzen/9000-series/amd-ryzen-9-9950x3d2-dual-edition.html)、マザーボードは [ASUS ROG STRIX B850-A GAMING WIFI](https://rog.asus.com/motherboards/rog-strix/rog-strix-b850-a-gaming-wifi/spec/) です。対応表のBIOSは 1066 以降です。搭載版と更新手順を確認してください。 [CPU対応表](https://www.asus.com/supportonly/rog%20strix%20b850-a%20gaming%20wifi/helpdesk_cpu/)
- メインメモリは 64GB の [Kingston FURY Beast DDR5-5600 64GB (32GB×2)](https://www.kingston.com/datasheets/KF556C40BBK2-64.pdf) です。メモリメーカーの対応表に KF556C40BBK2-64 が掲載されています。CPU個別の動作試験を示すものではありません。 [メモリの対応情報](https://www.kingston.com/jp/memory/search/model/110432/asus-rog-strix-b850-a-gaming-wifi-motherboard)
- 標準設定の目安 5600 MT/s、製品表記 5600 MT/s、初期設定 4800 MT/s。プロファイル設定や枚数で速度が変わります。定格を超える動作は保証されません。
- ケースは [Fractal Design North XL Chalk White TG Clear](https://assets.fractal-design.com/files/uxzbxy2o/production/b37905543999e978d5829a0baf766a6e086de742.pdf#page=5) です。GPU長の上限は413mm、空冷クーラー高の上限は185mmです。
- [MSI GeForce RTX 5080 16G VENTUS 3X OC](https://www.msi.com/Graphics-Card/GeForce-RTX-5080-16G-VENTUS-3X-OC/Specification) の長さは303mm、専用VRAMは16GBです。
- [MSI MAG CORELIQUID A13 360 WHITE](https://www.msi.com/Liquid-Cooling/MAG-CORELIQUID-A13-360/Specification) は360mmクラスの水冷です。ケース天面の対応サイズと照合しています。
- このほかに [Samsung 9100 PRO 8TB](https://download.semiconductor.samsung.com/resources/brochure/9100_PRO_Series_Brochure_10149294094747.pdf#page=3)、[WD_BLACK SN850X 8TB](https://documents.sandisk.com/content/dam/asset-library/en_us/assets/public/western-digital/product/internal-drives/wd-black-ssd/data-sheet-wd-black-sn850x-nvme-ssd.pdf#page=2)、[Microsoft Windows 11 Home 日本語版](https://www.microsoft.com/ja-jp/d/windows-11-home/dg7gmgf0krt0/000P?rtc=1)、[MSI MAG A1000GL PCIE5](https://www.msi.com/Power-Supply/MAG-A1000GL-PCIE5/Specification) を含みます。

手持ちの2本は購入リストから除かれます。リンクを知る人は、部品、手持ち指定、含まれる予算を確認できます。

#### 回答時の注意

- `owned` は手持ち品、`purchase` は購入予定品です。各部品の `slot` と `owned` で同型の複数個も区別できます。`owned_price` は手持ち参考額、`total_price` と `price` は構成全体の参考額です。新規購入分の `purchase_price` だけを `budget` と比較し、`remaining_budget` が残予算です。
- `fit.checks` は手持ち品を含む各項目の根拠です。搭載数、寸法、電源や冷却条件を照合し、`unverified` と条件付きの項目を伝えます。結果の `builder_url` を「3Dで確認・購入リストを見る」のリンクに使います。
- `found=false` のときは `reason` を確認します。予算不足なら `minimum_price` は新規購入の最低必要額、`shortfall` は不足額です。候補がない場合の明細は手持ち品のみです。交換などの変更は利用者に確認します。

## 15万円以内のゲーム用PCを試す

> 予算15万円でゲーム用PCを組みたい。必要なBIOS、メモリの対応状況と、ケースにGPUが収まるかを確認できる3Dリンクを教えて。

[ゲーム用の3D構成例](https://builder.gadgelog.org/#share-GB1-eyJwYXJ0cyI6eyJjcHUiOiJyNTUwMCIsImJvYXJkIjoicHJpbWVhNTIwbWsiLCJyYW0iOiJrZjMyLTE2IiwiY2FzZSI6InhyLWIiLCJzc2QiOiJudjMtNTAwZyIsIm9zIjoid2luMTFoIiwiZ3B1Ijoicng3NjAwIiwicHN1IjoibWFnYTY1MGJubCJ9fQ) の見積もりは149,560円です。CPU・マザーボード・メモリの判定は `conditional` です。

- CPUは [AMD Ryzen 5 5500](https://www.amd.com/en/support/downloads/drivers.html/processors/ryzen/ryzen-5000-series/amd-ryzen-5-5500.html)、マザーボードは [ASUS PRIME A520M-K](https://www.asus.com/motherboards-components/motherboards/prime/prime-a520m-k/techspec/) です。対応表のBIOSは 2423 以降です。搭載版と更新手順を確認してください。 [CPU対応表](https://www.asus.com/supportonly/prime%20a520m-k/helpdesk_cpu/)
- メインメモリは 16GB の [Kingston FURY Beast DDR4-3200 16GB (8GB×2)](https://www.kingston.com/datasheets/KF432C16BBK2_16.pdf) です。メモリメーカーの対応表に KF432C16BBK2/16 が掲載されています。CPU個別の動作試験を示すものではありません。 [メモリの対応情報](https://www.kingston.com/en/memory/search/model/101805/asus-prime-a520m-k-motherboard)
- 標準設定の目安 3200 MT/s、製品表記 3200 MT/s、初期設定 2400 MT/s。プロファイル設定や枚数で速度が変わります。定格を超える動作は保証されません。
- ケースは [MONTECH XR Black](https://www.montechpc.com/xr) です。GPU長の上限は420mm、空冷クーラー高の上限は175mmです。
- [SAPPHIRE PULSE Radeon RX 7600 8GB](https://www.sapphiretech.com/en/consumer/pulse-radeon-rx-7600-8g-gddr6) の長さは240mm、専用VRAMは8GBです。
- CPU付属のクーラーを使用します。
- このほかに [Kingston NV3 500GB](https://www.kingston.com/datasheets/SNV3S_jp.pdf#page=1)、[Microsoft Windows 11 Home 日本語版](https://www.microsoft.com/ja-jp/d/windows-11-home/dg7gmgf0krt0/000P?rtc=1)、[MSI MAG A650BNL](https://jp.msi.com/Power-Supply/MAG-A650BNL/Specification) を含みます。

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

## 既に導入済みのとき

接続先は引き続き [ガジェログビルダーのMCP](https://builder.gadgelog.org/mcp/) です。直接接続している場合は設定を残したまま再接続し、新しいセッションでツール一覧を更新してください。`initialize` の `serverInfo.version` が `1.2.0` で、`tools/list` の `check_build` と `suggest_build` に `owned` があることを確認します。

- Gemini CLI では、ローカルZIPから導入した場合は元の展開先を最新版に更新します。GitHub版とローカル版のどちらも `gemini extensions update gadgelog-builder-gemini` をターミナルで実行し、再起動後に `/extensions list` と `/mcp` を確認します。
- Codex では `codex plugin marketplace list` で元の配布元を確認し、その場所に最新版を展開して再起動します。`codex plugin list --json` で旧版が残っていれば、対象のプラグインだけを `codex plugin remove gadgelog-builder@gadgelog-builder-local` で外し、`codex plugin add gadgelog-builder@gadgelog-builder-local` で追加し直します。
- Claude Code では展開先を最新版に更新し、`claude --plugin-dir ./gadgelog-builder-claude` で起動し直します。`/mcp` で接続状況を確認してください。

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

各クライアントの公式資料と配布設定を照合しています。Codex CLI 0.154.0では、ローカル版をv1.1.0からv1.2.0に入れ替えて有効になることを確認しました。展開先の更新だけでは旧版が残ったため、対象プラグインの再追加が必要でした。検証環境のGemini CLI 0.1.7は拡張機能の管理コマンドに対応せず、Claude Codeは未導入のため、両者のインストールは未確認です。各CLIでの実際の会話は未検証です。利用するバージョンや管理者の設定によっては使えない場合があります。

## 3つのツール

- `search_parts` で型番や部品種別を検索します。例は `{"category":"cpu","query":"9700X","limit":1}` です。取得した登録IDを部品種別と組み合わせます。
- `check_build` に `{"parts":{"cpu":"r9700x","board":"b850plus","ram":"k56-32"}}` を渡すと、CPU・マザーボード・メモリの対応条件と参照先が返ります。[CPU対応表](https://www.asus.com/supportonly/tuf%20gaming%20b850-plus%20wifi/helpdesk_cpu/) と [メモリ対応表](https://www.kingston.com/jp/memory/search/model/110428/asus-tuf-gaming-b850-plus-wifi-motherboard) を個別に確認できます。
- `suggest_build` に `{"budget":150000,"use":"game"}` のように予算と用途を渡します。新規購入の予算は通常5万〜500万円、手持ち指定時は0〜500万円です。提案がない場合は `minimum_price` が条件に合う登録構成の最低額を示し、候補自体がないときは `null` です。

### 生成AIをPC上で動かす場合

> 予算40万円、専用VRAM 16GB以上でローカル生成AI用の構成を探して。専用VRAMとメインメモリは分けて教えて。

`{"budget":400000,"use":"ai","minVram":16}` を指定します。

[AI用の3D構成例](https://builder.gadgelog.org/#share-GB1-eyJwYXJ0cyI6eyJjcHUiOiJ1MjY1ayIsImJvYXJkIjoiYjg2MHBsdXMiLCJyYW0iOiJrNTYtMzIiLCJjYXNlIjoieHItYiIsInNzZCI6Im52My0ydCIsIm9zIjoid2luMTFoIiwiZ3B1IjoicnR4NTA2MHRpIiwiY29vbGVyIjoiYTEzLTM2MCIsInBzdSI6Im1hZ2E2NTBibmwifX0) の見積もりは395,260円です。CPU・マザーボード・メモリの判定は `listed` です。

- CPUは [Intel Core Ultra 7 265K](https://www.intel.com/content/www/us/en/products/sku/241063/intel-core-ultra-7-processor-265k-30m-cache-up-to-5-50-ghz/specifications.html)、マザーボードは [ASUS TUF GAMING B860-PLUS WIFI](https://www.asus.com/motherboards-components/motherboards/tuf-gaming/tuf-gaming-b860-plus-wifi/techspec/) です。CPU対応表のBIOS欄はALLです。旧在庫の出荷時BIOSは購入前に確認してください。 [CPU対応表](https://www.asus.com/motherboards-components/motherboards/tuf-gaming/tuf-gaming-b860-plus-wifi/helpdesk_qvl_cpu?model2Name=TUF-GAMING-B860-PLUS-WIFI)
- メインメモリは 32GB の [Kingston ValueRAM DDR5-5600 32GB (32GB×1)](https://www.kingston.com/datasheets/KVR56U46BD8-32.pdf) です。メモリメーカーの対応表に KVR56U46BD8-32 が掲載されています。CPU個別の動作試験を示すものではありません。 [メモリの対応情報](https://www.kingston.com/en/memory/search/model/110331/asus-tuf-gaming-b860-plus-wifi-motherboard)
- ケースは [MONTECH XR Black](https://www.montechpc.com/xr) です。GPU長の上限は420mm、空冷クーラー高の上限は175mmです。
- [MSI GeForce RTX 5060 Ti 16G VENTUS 2X OC PLUS](https://www.msi.com/Graphics-Card/GeForce-RTX-5060-Ti-16G-VENTUS-2X-OC-PLUS/Specification) の長さは227mm、専用VRAMは16GBです。
- [MSI MAG CORELIQUID A13 360](https://www.msi.com/Liquid-Cooling/MAG-CORELIQUID-A13-360/Specification) は360mmクラスの水冷です。ケース天面の対応サイズと照合しています。
- このほかに [Kingston NV3 2TB](https://www.kingston.com/datasheets/SNV3S_jp.pdf#page=1)、[Microsoft Windows 11 Home 日本語版](https://www.microsoft.com/ja-jp/d/windows-11-home/dg7gmgf0krt0/000P?rtc=1)、[MSI MAG A650BNL](https://jp.msi.com/Power-Supply/MAG-A650BNL/Specification) を含みます。

ローカルAI向けの候補は、RTXと、メインメモリが32GB以上かつ専用VRAM容量以上の構成から専用VRAMの多いものを優先します。同容量ならGPU・CPU・メモリ・SSDの構成を比較し、評価が同じ場合は安い構成を選びます。必要なVRAMはモデルと設定によって変わります。クラウドで使うときは `cloud` を指定します。

### HTTP APIを試す

手持ちのSSD 2本を使い、残りを100万円以内でそろえる例です。

```sh
curl -sS https://builder.gadgelog.org/mcp/suggest_build.php \
  -H 'Content-Type: application/json' \
  -d '{"budget":1000000,"use":"game","owned":{"ssd":"9100pro-8t","ssd2":"sn850x-8000"}}'
```

手持ち品を指定せず、予算15万円で探す例です。

```sh
curl -sS https://builder.gadgelog.org/mcp/suggest_build.php \
  -H 'Content-Type: application/json' \
  -d '{"budget":150000,"use":"game"}'
```

## 確認範囲とデータの扱い

- `status` の対象はCPU・マザーボード・メモリです。規格の不一致は `incompatible`、対応情報の不足は `unverified`、未選択は `partial`、BIOSなどの条件付きは `conditional`、照合範囲で追加条件がない場合は `listed` です。個別の根拠は `checks` にあります。動作や取り付けは保証しません。
- GPU長、空冷クーラー高などは3D画面の「相性チェック」で確認できます。配線や取り付け時の干渉はメーカー資料でも確認してください。3Dはイメージで、実物と異なる場合があります。
- XMP・EXPO対応メモリを標準設定で使う構成も、条件付きで候補に含めます。標準設定では製品表記より速度が下がる場合があり、プロファイル適用時の動作は保証しません。
- 金額は編集部の予算目安です。2027年1月1日時点の国内相場を参考に、一部の部品の金額を改定しました。相場を確認できていない部品もあります。販売価格や在庫は自動取得していません。購入前に販売ページをご確認ください。Web版にはAmazonの広告リンクがあります。
- 送信先はビルダーのMCPサーバーです。ツールに渡す検索条件・部品ID・予算などが送信されます。氏名、住所、認証情報は不要です。注文・支払い・公開・削除・保存の操作はできません。`builder_url` は選択した部品のIDを含み、リンクを知る人が開けます。

## クライアント公式資料

- [Gemini CLIの拡張機能](https://geminicli.com/docs/extensions/reference/) ・ [MCPサーバー](https://geminicli.com/docs/tools/mcp-server/)
- [CodexのMCP設定](https://developers.openai.com/codex/mcp) ・ [プラグイン](https://developers.openai.com/plugins/build/plugins) ・ [CLIリファレンス](https://developers.openai.com/codex/cli/reference)
- [Claude CodeのMCP設定](https://code.claude.com/docs/en/mcp) ・ [CLIリファレンス](https://code.claude.com/docs/en/cli-reference)
