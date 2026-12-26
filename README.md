# IwashiKit

IllustratorのJSXから分版プレビューの表示を切り替えたり、選択したオブジェクトの色を高速にGCR変換したりできる無料のプラグインです。Illustrator 2024以降、macOS 14以降（Appleシリコン・Intel）とWindows x64に対応しています。

> **Adobe Exchangeで現在配布しているのは、1.0.5より前のバージョンです。** 1.0.5をお使いになる場合は、GitHubからZXPをダウンロードしてください。

[**IwashiKit 1.0.5 をダウンロード（ZXP）**](https://github.com/Yamonov/IwashiKit/releases/download/v1.0.5/IwashiKit-1.0.5.zxp) ・ [紹介ページと画面例](https://iwashi.org/app/others/ja/index.html#iwashikit) ・ [Adobe Exchange](https://exchange.adobe.com/apps/cc/206298?pluginId=206298)

[対応環境・利用できるAIPとJSX API・使用例](API.md)

## GitHubからダウンロードしたZXPのインストール

1. [aescriptsのZXP/UXP Installer](https://aescripts.com/learn/post/zxp-installer)をダウンロードしてインストールします。
2. Illustratorを終了します。Adobe ExchangeからIwashiKitをインストールしている場合は、Creative Cloudデスクトップアプリの「プラグインを管理」でIwashiKitの「…」を開き、[「アンインストール」](https://helpx.adobe.com/jp/creative-cloud/apps/integration-with-other-apps/manage-plugins/uninstall-plugins-extensions-with-creative-cloud-desktop-app.html)を選びます。
3. Illustratorの `Plug-ins` フォルダー内に `IwashiKit.aip` が残っていないことを確認します。以前手動で入れたものが残っている場合は、`Plug-ins` フォルダーの外へ移動してください。
   - macOSの例　`/Applications/Adobe Illustrator 2027/Plug-ins/extensions/`
   - Windowsの例　`C:\Program Files\Adobe\Adobe Illustrator 2027\Plug-ins\Extensions\`
4. macOSでは、ダウンロードした `IwashiKit-1.0.5.zxp` をZXP/UXP Installerのウィンドウにドラッグ＆ドロップします。WindowsではZXPファイルをダブルクリックします。画面の案内に従ってインストールしてください。
5. Illustratorを起動し、「ウィンドウ」→「エクステンション」→「IwashiKit」を開き、「概要」に **Version 1.0.5** と表示されることを確認します。

## 対応スクリプト

JSXは別途ダウンロードしてください。

- [GCRコンバータ](https://iwashi.org/app/scripts/ja/index.html#script-cmykto100gcrconverter-ai-jsx)は、色の見え方をできるだけ保ちながら、印刷時に色が安定しやすいCMYK値に変換します。JSX 3.1.6とIwashiKit 1.0.5の組み合わせで、RGB文書をCMYKに変換する前に、プロファイル、レンダリングインテント、黒点補正を確認できます。
- [ToggleBlackPlate.jsx](https://iwashi.org/app/scripts/ja/index.html#script-toggleblackplate-jsx)は、分版プレビューのK版の表示・非表示を切り替えます。

---

## IwashiKit for Illustrator

IwashiKit is a free plug-in that lets JSX scripts control Separations Preview and perform fast GCR conversions on selected artwork. It supports Illustrator 2024 or later on macOS 14 or later (Apple silicon and Intel) and Windows x64.

> **The version on Adobe Exchange is currently older than 1.0.5.** For version 1.0.5, download the ZXP from GitHub.

[**Download IwashiKit 1.0.5 (ZXP)**](https://github.com/Yamonov/IwashiKit/releases/download/v1.0.5/IwashiKit-1.0.5.zxp) · [Overview and screenshots](https://iwashi.org/app/others/en/index.html#iwashikit) · [Adobe Exchange](https://exchange.adobe.com/apps/cc/206298?pluginId=206298)

[Supported platforms, plug-ins and JSX API examples](API.md#english)

### Install the ZXP from GitHub

1. Download and install [ZXP/UXP Installer from aescripts](https://aescripts.com/learn/post/zxp-installer).
2. Quit Illustrator. If you installed IwashiKit from Adobe Exchange, open **Manage plugins** in the Creative Cloud desktop app, select **…** next to IwashiKit and choose **Uninstall**.
3. Check that no `IwashiKit.aip` remains in Illustrator’s `Plug-ins` folder. If you previously installed a copy manually, move it outside the `Plug-ins` folder.
   - macOS example — `/Applications/Adobe Illustrator 2027/Plug-ins/extensions/`
   - Windows example — `C:\Program Files\Adobe\Adobe Illustrator 2027\Plug-ins\Extensions\`
4. On macOS, drag `IwashiKit-1.0.5.zxp` onto the ZXP/UXP Installer window. On Windows, double-click the ZXP file. Follow the installer prompts.
5. Start Illustrator and choose **Window → Extensions → IwashiKit**. Check that the overview shows **Version 1.0.5**.

### Compatible scripts

Download the JSX scripts separately.

- [GCR Converter](https://iwashi.org/app/scripts/en/index.html#script-cmykto100gcrconverter-ai-jsx) adjusts CMYK values for more consistent printing while keeping colors close to their original appearance. With JSX 3.1.6 and IwashiKit 1.0.5, you can check the profiles, rendering intent and black point compensation before converting an RGB document to CMYK.
- [ToggleBlackPlate.jsx](https://iwashi.org/app/scripts/en/index.html#script-toggleblackplate-jsx) toggles the black plate in Separations Preview.
