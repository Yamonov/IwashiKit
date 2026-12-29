# IwashiKit 2.0.0 — Illustrator AIP / JSX API

[English](#english) · [インストール方法](README.md) · [macOS・Windows 共通 ZXP](https://github.com/Yamonov/IwashiKit/releases/download/v2.0.0/IwashiKit-2.0.0.zxp)

## 利用できるプラグイン

Illustrator 2024以降に対応しています。ZXPには次の2種類のネイティブプラグインと、設定用のIwashiKitパネルとIllustrator 2027用のIwashi Linksパネルが含まれます。

| 環境 | ZXP内のファイル |
|---|---|
| macOS 14以降、Appleシリコン・Intel | `mac/IwashiKit.aip` |
| Windows x64 | `win/IwashiKit.aip` |

ZXPをインストールしてIllustratorを再起動し、「ウィンドウ」→「エクステンション」→「IwashiKit」の「一般」で、読み込まれた版を確認します。Illustrator 2027では「ウィンドウ」→「Iwashi Links」でリンクパネルを開けます。

[SampleJSX.zip](https://github.com/Yamonov/IwashiKit/releases/download/v2.0.0/SampleJSX.zip) 内のGCRコンバータ 3.1.8では、RGB文書をCMYKに変換する前にプロファイルを確認できます。IwashiKit 1.0.5以降ではレンダリングインテントと黒点補正も表示します。対応する旧版ではプロファイルだけを表示します。プラグインがない場合はCMYK文書で実行してください。

**変換の範囲**　RGBからCMYKへの変換は文書全体に適用されます。次のオプション画面でキャンセルしても、CMYKへの変換は残ります。GCR処理の対象は選択したオブジェクトです。

## JSXから利用する

パネルの「GCR結果を取得」などで「共通ファイルを使う例を表示」をオンにして `IwashiKit.jsxinc` を保存し、呼び出すJSXと同じフォルダに置きます。サンプルのGCRコンバータには、このファイルは不要です。

| 関数 | 用途 |
|---|---|
| `IwashiKit.isAvailable()` / `IwashiKit.info()` | 応答の有無を確認。版は `info().version` で取得 |
| `IwashiKit.Links.list().items` | 現在の文書の配置とリンク情報を取得 |
| `IwashiKit.Images.inspect(file)` | 配置せずに画像ファイルの情報を取得 |
| `IwashiKit.Separations.list()` | CMYK文書の分版一覧を取得。必要に応じてオーバープリントプレビューに切り替わります |
| `IwashiKit.Separations.toggle("K")` | K版の表示を切り替え。複数の版は配列で、特色は一覧の `id` で指定 |
| `IwashiKit.GCR.convert(space, values, options)` | 1色のGCR変換結果をCMYKの配列で取得。文書の変更なし |
| `IwashiKit.GCR.convertBatch(inputs, options)` | 複数色の計算。戻り値は `colors`、`cmykProfile`、`rgbProfile`。RGB入力がなければ `rgbProfile` は `null` |
| `IwashiKit.GCR.listSwatches()` | 除外候補のスウォッチを取得。文書やスウォッチを変更したら再取得 |
| `IwashiKit.GCR.apply(options)` | **CMYK文書の選択範囲を書き換えます。** RGB文書のモード変換は行いません |
| `IwashiKit.GCR.isAvailable()` | GCR機能を確認 |
| `IwashiKit.GCR.supportsOutputOptions()` / `supportsRGBBlack()` / `supportsBoostSettings()` | GCRの出力設定、RGBブラック、詳細設定への対応を個別に確認 |

### 色の数値だけを取得する例

RGBは0〜255、CMYKは0〜100%、LabはD50でL*が0〜100、a*とb*が−128〜127です。入力と出力では、それぞれ前面の文書と同じカラーモードなら文書のプロファイルを優先し、それ以外は作業用を使用します。文書を開かずに実行できます。

```javascript
#target illustrator
#include "IwashiKit.jsxinc"
if (IwashiKit.isAvailable() && IwashiKit.GCR.isAvailable()) {
    var result = IwashiKit.GCR.convertBatch([
        {space: "RGB", values: [65, 80, 99]},
        {space: "CMYK", values: [60, 40, 25, 12]}
    ]);
    alert(result.cmykProfile.name + "\n" + result.colors[0].join(", "));
}
```

### Illustratorのカラー設定を取得する例

1.0.5から、以下のメッセージを直接送信できます。共通ファイルは不要です。設定の変更や文書の変換は行いません。

```javascript
#target illustrator
try {
    var reply = app.sendScriptMessage("IwashiKit", "getDocumentConversionSettings", "");
    if (!/^schemaVersion\t1\r?\n/.test(reply)) throw Error(reply);
    alert(reply);
} catch (e) {
    alert("Could not read color settings. Check that IwashiKit 1.0.5 or later is installed.");
}
```

応答はタブ区切りです。`renderingIntent` は `perceptual`（知覚的）、`relative`（相対的な色域を維持）、`saturation`（彩度）、`absolute`（絶対的な色域を維持）のいずれかです。`blackPointCompensation` は `1` がオン、`0` がオフです。

この値はIllustratorのカラー設定です。上記の数値APIのRGB・LabからCMYKへの変換では、相対的な色域を維持、黒点補正なしで計算します。Illustratorのドキュメントモード変換と同じ数値になるとは限りません。

## English

[Installation](README.md#installation) · [Download the ZXP](https://github.com/Yamonov/IwashiKit/releases/download/v2.0.0/IwashiKit-2.0.0.zxp)

The ZXP includes native plug-ins for macOS 14 or later (Apple silicon and Intel) and Windows x64, the IwashiKit settings panel and the Iwashi Links panel for Illustrator 2027. Use Illustrator 2024 or later. Restart Illustrator and check the loaded version under **Window → Extensions → IwashiKit → General**. In Illustrator 2027, choose **Window → Iwashi Links** to open the links panel.

GCR Converter 3.1.8 in [SampleJSX.zip](https://github.com/Yamonov/IwashiKit/releases/download/v2.0.0/SampleJSX.zip) shows the source and destination profiles before RGB conversion. Since version 1.0.5, IwashiKit has also supplied the rendering intent and black point compensation setting. Without the plug-in, start with a CMYK document. Converting to CMYK affects the entire document and remains in effect if you cancel the subsequent GCR options dialog. GCR applies to the selection.

To use the first example above, save `IwashiKit.jsxinc` from the panel next to your JSX file. The standalone converter does not need this include file.

- **Availability** — `IwashiKit.isAvailable()` checks the plug-in. `IwashiKit.info().version` returns its version. Under `IwashiKit.GCR`, use `isAvailable()`, `supportsOutputOptions()`, `supportsRGBBlack()` and `supportsBoostSettings()` to check capabilities.
- **Links and images** — `IwashiKit.Links.list().items` returns the placements in the active document. Use `IwashiKit.Images.inspect(file)` to inspect an image without placing it.
- **Separations** — `IwashiKit.Separations.list()` lists plates in a CMYK document and can enable Overprint Preview. Call `toggle("K")` on the same object to toggle black, or pass an array of process codes or plate IDs.
- **Numeric conversion** — `IwashiKit.GCR.convert("RGB", [65, 80, 99])` returns CMYK percentages. `convertBatch()` returns `colors`, `cmykProfile` and `rgbProfile` (null without RGB input). Both work without an open document. A matching document profile takes precedence over the working space.
- **Artwork** — `IwashiKit.GCR.listSwatches()` returns candidates for exclusion. `IwashiKit.GCR.apply()` edits the selection in a CMYK document. It does not change the document color mode.
- **Illustrator color settings** — The second example uses the read-only `getDocumentConversionSettings` message added in 1.0.5. It requires no include file. The tab-separated response reports `renderingIntent` as `perceptual`, `relative`, `saturation` or `absolute`, and `blackPointCompensation` as `1` (on) or `0` (off). Numeric RGB/Lab conversion uses relative colorimetric intent without black point compensation. Results can differ from Illustrator’s document conversion.
