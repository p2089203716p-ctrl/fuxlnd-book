# FUXLND Book

在印刷前，用可以拖动书角的画册预览开本、页序和装帧。

**[在线试翻与下载](https://p2089203716p-ctrl.github.io/fuxlnd-book/)** · [打开网页版](https://p2089203716p-ctrl.github.io/fuxlnd-book/reader.html?v=1.3.1)

- 选择图片文件夹，按文件名自然排序，自动匹配常见比例。每张图片占一个完整单页。
- 拖动翻页、双击放大，在装帧设置中调整书壳、书签、标签、纸张和桌面。
- 替换画页、调整页序，保存成可继续编辑的独立 HTML 画册。

演示画册 **FORM STUDIES** 采用 2.35∶1 横向单页。导入的图片在本机处理。导出的 HTML 包含画页原图，分享前请确认内容。

## v1.3.1 更新 · 大画册连续翻页

- 翻页时预载前后几页，缩略图栏使用小图。离开当前页后，远处的预览会释放。
- 双击放大时按需读取当前跨页的原图。保存副本仍会保留原始图片、页序和封皮设置。
- 已有画册可以用新版桌面应用打开，再保存为独立 HTML 副本。直接用浏览器打开旧文件仍会运行文件中附带的旧版预览器。

[查看更新说明并下载 v1.3.1](https://github.com/p2089203716p-ctrl/fuxlnd-book/releases/tag/v1.3.1)

## v1.3.0 更新 · 从封面翻到封底

- **封面与封底** 现在可以像翻硬壳书一样打开和合上。点底栏「封面」或「封底」可直接跳转，也可以按 Home 或 End。
- **单独换图** 点「封皮」或直接拖入图片，两面可分别选择完整显示或铺满裁边。封皮不占内页页码，也不影响自动开本。
- **文件夹导入** 将图片命名为 `封面.jpg` 和 `封底.jpg`，程序会自动分配。也支持 `cover`、`front-cover` 和 `back-cover`。
- **保存和重开** 「保存副本」会保留两面原图、适配方式和打开时是否显示封面。用新版桌面应用打开旧版 HTML 画册即可添加封皮。

[查看更新说明并下载 v1.3.0](https://github.com/p2089203716p-ctrl/fuxlnd-book/releases/tag/v1.3.0)

## 桌面版

| 平台 | 下载 | 说明 |
| --- | --- | --- |
| Windows 10 / 11 x64 | [Windows ZIP](https://p2089203716p-ctrl.github.io/fuxlnd-book/FUXLND-Book-Windows-x64.zip?v=1.3.1) | 独立窗口，需 [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/#download-section)。未签名，已交叉编译，尚未在 Windows 实机测试。 |
| macOS 13 及以上 | [Mac ZIP](https://p2089203716p-ctrl.github.io/fuxlnd-book/FUXLND-Book-macOS.zip?v=1.3.1) | 支持 Apple 芯片和 Intel。本地签名，未做 Apple 公证。 |

在桌面应用中使用 Ctrl+O 或 ⌘O 打开之前保存的 HTML 画册。
