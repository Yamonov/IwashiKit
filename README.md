# IwashiKit

IllustratorのJSXから分版プレビューの表示を切り替えたり、選択したオブジェクトの色を高速にGCR変換したりできる無料のプラグインです。Illustrator 2024以降、macOS 14以降（Appleシリコン・Intel）とWindows x64に対応しています。

> **Adobe Exchangeで現在配布しているのは、1.0.3より前のバージョンです。** 1.0.3をお使いになる場合は、GitHubからZXPをダウンロードしてください。

[**IwashiKit 1.0.3 をダウンロード（ZXP）**](https://github.com/Yamonov/IwashiKit/releases/download/v1.0.3/IwashiKit-1.0.3.zxp) ・ [紹介ページと画面例](https://iwashi.org/app/others/ja/index.html#iwashikit) ・ [Adobe Exchange](https://exchange.adobe.com/apps/cc/206298?pluginId=206298)

## GitHubからダウンロードしたZXPのインストール

1. [aescriptsのZXP/UXP Installer](https://aescripts.com/learn/post/zxp-installer)をダウンロードしてインストールします。
2. Illustratorを終了します。Adobe ExchangeからIwashiKitをインストールしている場合は、Creative Cloudデスクトップアプリの「プラグインを管理」でIwashiKitの「…」を開き、[「アンインストール」](https://helpx.adobe.com/jp/creative-cloud/apps/integration-with-other-apps/manage-plugins/uninstall-plugins-extensions-with-creative-cloud-desktop-app.html)を選びます。
3. Illustratorの `Plug-ins` フォルダー内に `IwashiKit.aip` が残っていないことを確認します。以前手動で入れたものが残っている場合は、`Plug-ins` フォルダーの外へ移動してください。
   - macOSの例　`/Applications/Adobe Illustrator 2027/Plug-ins/extensions/`
   - Windowsの例　`C:\Program Files\Adobe\Adobe Illustrator 2027\Plug-ins\Extensions\`
4. macOSでは、ダウンロードした `IwashiKit-1.0.3.zxp` をZXP/UXP Installerのウィンドウにドラッグ＆ドロップします。WindowsではZXPファイルをダブルクリックします。画面の案内に従ってインストールしてください。
5. Illustratorを起動し、「ウィンドウ」→「エクステンション」→「IwashiKit」を開き、「概要」に **Version 1.0.3** と表示されることを確認します。

## 対応スクリプト

JSXは別途ダウンロードしてください。

- [GCRコンバータ](https://iwashi.org/app/scripts/ja/index.html#script-cmykto100gcrconverter-ai-jsx)は、色の見え方をできるだけ保ちながら、印刷時に色が安定しやすいCMYK値に変換します。JSX 3.1.4とIwashiKit 1.0.3の組み合わせで、プリセットや選択の復元を利用できます。
- [ToggleBlackPlate.jsx](https://iwashi.org/app/scripts/ja/index.html#script-toggleblackplate-jsx)は、分版プレビューのK版の表示・非表示を切り替えます。

---

## IwashiKit for Illustrator

IwashiKit is a free plug-in that lets JSX scripts control Separations Preview and perform fast GCR conversions on selected artwork. It supports Illustrator 2024 or later on macOS 14 or later (Apple silicon and Intel) and Windows x64.

> **The version on Adobe Exchange is currently older than 1.0.3.** For version 1.0.3, download the ZXP from GitHub.

[**Download IwashiKit 1.0.3 (ZXP)**](https://github.com/Yamonov/IwashiKit/releases/download/v1.0.3/IwashiKit-1.0.3.zxp) · [Overview and screenshots](https://iwashi.org/app/others/en/index.html#iwashikit) · [Adobe Exchange](https://exchange.adobe.com/apps/cc/206298?pluginId=206298)

### Install the ZXP from GitHub

1. Download and install [ZXP/UXP Installer from aescripts](https://aescripts.com/learn/post/zxp-installer).
2. Quit Illustrator. If you installed IwashiKit from Adobe Exchange, open **Manage plugins** in the Creative Cloud desktop app, select **…** next to IwashiKit and choose **Uninstall**.
3. Check that no `IwashiKit.aip` remains in Illustrator’s `Plug-ins` folder. If you previously installed a copy manually, move it outside the `Plug-ins` folder.
   - macOS example — `/Applications/Adobe Illustrator 2027/Plug-ins/extensions/`
   - Windows example — `C:\Program Files\Adobe\Adobe Illustrator 2027\Plug-ins\Extensions\`
4. On macOS, drag `IwashiKit-1.0.3.zxp` onto the ZXP/UXP Installer window. On Windows, double-click the ZXP file. Follow the installer prompts.
5. Start Illustrator and choose **Window → Extensions → IwashiKit**. Check that the overview shows **Version 1.0.3**.

### Compatible scripts

Download the JSX scripts separately.

- [GCR Converter](https://iwashi.org/app/scripts/en/index.html#script-cmykto100gcrconverter-ai-jsx) adjusts CMYK values for more consistent printing while keeping colors close to their original appearance. Use JSX 3.1.4 with IwashiKit 1.0.3 for presets and selection restoration.
- [ToggleBlackPlate.jsx](https://iwashi.org/app/scripts/en/index.html#script-toggleblackplate-jsx) toggles the black plate in Separations Preview.
