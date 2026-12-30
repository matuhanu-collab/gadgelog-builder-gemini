# ガジェログビルダー for Gemini CLI

予算から自作PCの組み合わせを探したり、手持ちのパーツの相性を調べたりできる、ガジェログ編集部のGemini CLI拡張機能です。

[ブラウザの3Dビルダー](https://builder.gadgelog.org/) ・ [接続ガイドとAPI例](https://builder.gadgelog.org/ai/) ・ [Gemini CLIの拡張機能リファレンス](https://geminicli.com/docs/extensions/reference/)

## 導入

拡張機能とStreamable HTTPに対応したGemini CLIを使います。ターミナルで次のいずれかを実行してください。

GitHubから追加する場合

```sh
gemini extensions install https://github.com/matuhanu-collab/gadgelog-builder-gemini
```

配布ZIPを使う場合は、展開したフォルダが見える場所で実行します。

```sh
gemini extensions install ./gadgelog-builder-gemini
```

接続先と権限を確認してから追加します。Gemini CLIを再起動し、`/extensions list` と `/mcp` で認識を確認してください。

## 相談の例

> 予算30万円、黒いケースでゲーム用の自作PCを組みたい。候補のCPUとマザーボードを照合して、必要なBIOSとメモリの動作確認状況も教えて。

- `search_parts` で型番やカテゴリから製品を探せます。
- `suggest_build` で予算に合う構成を探せます。
- `check_build` で選んだパーツの組み合わせを確認できます。

## 通信先と結果の読み方

接続先は https://builder.gadgelog.org/mcp/ です。検索条件やパーツIDなど、ツールに渡した引数が送信されます。氏名・住所や注文情報は不要です。3つのツールは読み取り専用で、商品の注文は行いません。

予算額は目安です。商品の実売価格と在庫は購入先で、BIOSやメモリの動作条件はメーカーの最新情報で確認してください。Web版にはAmazonの広告リンクがあります。

## 削除

```sh
gemini extensions uninstall gadgelog-builder-gemini
```
