# Kujo Icons for Zed

Display the official Kujo K beside `.kujo` files in the project panel and editor tabs. Other file types use Zed’s default icons. Install [Kujo for Zed](https://github.com/kujolang/kujo-zed) separately for syntax highlighting and language services.

## Install from source

Clone this repository, run **zed: install dev extension** from the command palette and select the cloned directory. Select **Kujo Icons Light** or **Kujo Icons Dark** in the icon theme picker.

To follow your system appearance and display icons in tabs, merge these settings into your Zed settings file. Keep any other tab preferences.

```json
{
  "icon_theme": {
    "mode": "system",
    "light": "Kujo Icons Light",
    "dark": "Kujo Icons Dark"
  },
  "tabs": { "file_icons": true }
}
```

Open a project containing a Kujo file and a Markdown file. Check that only the Kujo file displays the K, with a black square on light backgrounds and a white square on dark backgrounds.

The SVGs come from [Kujo Language Tools](https://github.com/kujolang/kujo/tree/main/tools/vscode-kujo-extension/icons).
