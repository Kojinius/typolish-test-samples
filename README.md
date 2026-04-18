# Typolish テストサンプル集

[Typolish](https://typolish.com) の AIチェック機能（AIプルーフリーダー）をテストするためのサンプルページ集です。

**公開URL**: https://kojinius.github.io/typolish-test-samples/

## サンプル一覧

| サンプル | カテゴリ | 誤り数 | 公開URL |
|---------|---------|-------|---------|
| TYPO-01 | 誤字・表記ゆれ | 10件 | https://kojinius.github.io/typolish-test-samples/samples/typo.html |
| GRAMMAR-01 | 文法ミス | 12件 | https://kojinius.github.io/typolish-test-samples/samples/grammar.html |
| LAYOUT-01 | レイアウト・タイポグラフィ | 8件 | https://kojinius.github.io/typolish-test-samples/samples/layout.html |
| CONTRAST-01 | アクセシビリティ | 8件 | https://kojinius.github.io/typolish-test-samples/samples/contrast.html |
| FLYER-01 | 複合（チラシ型） | 10件 | https://kojinius.github.io/typolish-test-samples/samples/flyer.html |

各サンプルには対応する **正解原稿** (`*.answer.txt`) があり、Typolish の Lv2（原稿貼付）モードのテスト用に使えます。

## テスト方法

### Lv1 — 画像のみで AIチェック

1. サンプルページを Chrome 等で開く
2. スクリーンショットを撮る
3. Typolish に画像 Proof としてアップロード
4. 「AIチェック」ボタン実行

### Lv2 — 原稿貼付モード

1. サンプルページをスクリーンショット or URL キャプチャで Proof 作成
2. Proof の編集モーダルで「原稿テキスト」に対応する `*.answer.txt` の内容（誤り一覧セクションは除く）を貼り付け
3. 「AIチェック」ボタン実行

### Lv3 — Web 参照モード（URL 自動 fetch）

1. Typolish の URL キャプチャ機能に本サンプルの公開 URL を貼り付けて Proof 作成
2. 「AIチェック」ボタン実行（`proof.sourceURL` から自動で本文 fetch される）

## 注意事項

**本サイト上のすべてのコンテンツは、Typolish の AI校正機能をテストする目的で作成された架空のサンプルです**。実在のサービス・イベント・企業・個人とは一切関係ありません。

## ローカルでの確認

```bash
cd samples/
python -m http.server 8000
# http://localhost:8000/ で各サンプルを確認
```

## ライセンス

MIT
