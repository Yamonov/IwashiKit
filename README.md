# IwashiKit

![IwashiKit icon](images/iwashikit.png)

IwashiKit brings several Adobe Illustrator plug-ins together in one package for macOS and Windows. Version 2.0 combines the tools previously available on Adobe Exchange with a new links panel and a built-in update checker.

Use IwashiKit to manage linked files much as you would in InDesign, speed up gray component replacement (GCR), and control typography and preview settings. The plug-in stays in the background as you work. Its [JSX API](API.md) also gives your scripts access to the same color calculations and link information.

- **Compatibility** — IwashiKit and Iwashi Links support Illustrator 2024 or later on macOS 14 or later (Apple silicon or Intel) or Windows x64.
- **Languages** — The IwashiKit and Iwashi Links panels use Japanese or English to match Illustrator’s interface language.

## Installation

Quit Illustrator before installing.

> [!NOTE]
> If you installed the original 2.0.0 package and **Window > Iwashi Links** is missing in Illustrator 2024–2026, [download the revised ZXP](https://github.com/Yamonov/IwashiKit/releases/download/v2.0.0/IwashiKit-2.0.0.zxp) and reinstall it. The version number is unchanged, so the update checker won’t prompt you.

> [!IMPORTANT]
> The versions distributed through Adobe Exchange have been discontinued. If you installed **IwashiKit**, **Autopalt**, **TrimViewGuide**, or **ColorPanelMode** from Adobe Exchange, uninstall those versions in the Creative Cloud desktop app before continuing.

1. Download the `.zxp` file from the [latest IwashiKit release](https://github.com/Yamonov/IwashiKit/releases/latest). The same file works on macOS and Windows.
2. Download and install [ZXP/UXP Installer from aescripts](https://aescripts.com/learn/post/zxp-installer).
3. Open the installer and drag the `.zxp` file into its window. Follow the prompts to finish installing.

Start Illustrator and choose **Window > Extensions > IwashiKit**. The **General** tab shows the installed version.

The [sample scripts](https://github.com/Yamonov/IwashiKit/releases/latest/download/SampleJSX.zip) are a separate download. Unzip the archive, then choose **File > Scripts > Other Script…** in Illustrator and select a script from the `SampleJSX` folder.

## Features

Open **Window > Extensions > IwashiKit** to turn Iwashi Links, TrimViewGuide, Auto palt, and ColorPanelMode on or off individually. All four are enabled by default on supported versions of Illustrator. Turning a feature off stops its automatic actions.

To check for a new version, click **Check for IwashiKit updates** on the **General** tab or choose the same command from the Iwashi Links panel menu. You decide when to download and install an update.

![The General tab with the installed version and the update button](images/iwashikit-general.png)

*This screenshot shows version 1.0.6. After installing IwashiKit 2.0, the General tab should show Version 2.0.0.*

### Iwashi Links

Choose **Window > Iwashi Links** to open an InDesign-style links panel. It lists every linked file and can group multiple placements of the same file under one expandable row.

![Iwashi Links expanded across the screen and at its minimum width](images/iwashi-links.png)

Use the panel menu to relink files to a folder or replace them with files that have the same base name and a different extension. You can also choose which installed version of Photoshop or Illustrator opens a file, reveal it in Finder or File Explorer, or open it in Adobe Bridge.

Collapse the panel to an icon, keep it as narrow as Illustrator’s built-in Links panel, or use the expand button for a wider view. If you have a second display, try keeping the panel hidden until you need it, then expanding it to fill that display.

Because Iwashi Links appears in the **Window** menu, you can assign it a shortcut in **Edit > Keyboard Shortcuts**. For a key combination Illustrator won’t accept, run `OpenIwashiLinksPanel.jsx` through Scripta! to show or hide the panel. The script calls this command.

```js
app.executeMenuCommand("IwashiKit Links Panel");
```

### GCR conversion

The `CMYKto100GCRConverter_ai.jsx` script adjusts the CMYK values of selected artwork to make colors more stable on press. IwashiKit’s native library improves the precision of the calculations and can make them hundreds of times faster than the JSX implementation alone.

The script opens a compact dialog where you can choose a preset or reuse your previous settings. Click **Show details** to edit the conversion options.

![Compact and expanded views of the GCR conversion options](images/gcr-options.jpg)

#### What is 100% GCR?

CMYK printing uses cyan, magenta, yellow, and black. When a color uses all three chromatic inks, a change in their balance on press can shift both its saturation and its hue.

Gray component replacement substitutes black ink for the neutral component shared by cyan, magenta, and yellow. With 100% GCR, a color can often be reproduced with black and just one or two of the other inks. The aim is to preserve the original appearance while making the printed color less sensitive to changes in ink balance.

### TrimViewGuide

Illustrator normally hides guides when you choose **View > Trim View**. TrimViewGuide adds two commands to the **View** menu.

- **Preserve Guides in Trim View** keeps guides visible in Trim View.
- **OP Preview in Trim View** turns on Overprint Preview in Trim View. This option is available in CMYK documents when guide preservation is on.

For an InDesign-like shortcut, assign **W** to Trim View in Illustrator’s Keyboard Shortcuts dialog. On Windows, use a modifier such as **Ctrl** with the key.

### Auto palt

![Autopalt panel with the automatic switch, Proportional Metrics checkbox, and OpenType shortcut](images/auto-palt.png)

With kerning set to **Metrics**, manually adjusting one pair of characters can shift other characters unexpectedly. For fonts that support it, enabling **Proportional Metrics** (`palt`) in the OpenType panel helps keep those adjustments predictable.

Auto palt turns Proportional Metrics on when you choose Metrics and off when you choose another kerning setting. Choose **Window > Autopalt** to open the panel. Click **A** to turn automatic switching off or back on. Click **→** to open the OpenType panel.

### ColorPanelMode

Illustrator can leave the Color panel set to RGB sliders even when you open a CMYK document. Switching back each time means choosing a mode from the panel menu or Shift-clicking the color spectrum.

ColorPanelMode lets you choose a slider mode for CMYK documents and another for RGB documents. It applies your choice when you create, open, or switch documents, or change the document color mode. You can still switch sliders manually as you work. The artwork’s colors stay unchanged.
