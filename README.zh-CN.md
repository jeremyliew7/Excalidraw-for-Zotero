# Excalidraw for Zotero

[下载最新版](https://github.com/jeremyliew7/Excalidraw-for-Zotero/releases/latest)  |  [English](README.md)

一边读 PDF，一边画结构图。把高亮、截图和自己的理解连起来，回看时可以直接跳到原文。

![在 PDF 旁整理高亮、评论和截图](docs/reading-zh.png)

## 安装与更新

1. 在[最新版本](https://github.com/jeremyliew7/Excalidraw-for-Zotero/releases/latest)的附件中下载以 **.xpi** 结尾的文件，保留原文件格式。
2. 打开 Zotero 的 **工具 → 插件**，点击齿轮，选择 **从文件安装插件**。
3. 选中下载的 XPI 文件，确认安装。

适用于 Zotero 10.0.x。已在 Windows 的 Zotero 10.0.10 上验证，其他平台尚未实测。

如果之前安装过 0.7.0 或更早的本地预览版，请先保存并关闭画布，停用旧插件，再手动安装一次公开版。公开版使用新的插件 ID。保留原有附件和 Zotero 配置目录，就可以继续使用原画布和本机历史。

以后在插件管理器的齿轮菜单里选择 **检查更新**，也可以保持自动更新开启。更新需要能访问 GitHub Releases。[更新清单](https://github.com/jeremyliew7/Excalidraw-for-Zotero/releases/latest/download/updates.json)由 Zotero 自动读取，手动安装只需要 XPI 文件。

## 从一份 PDF 开始

- **打开画布**　点击 PDF 顶部的 Excalidraw 图标。在右侧画图，再点一次即可收起。下次优先打开这份 PDF 上次使用的画布。
- **整理批注**　点击带数字的书本图标，按页浏览当前 PDF 的批注。可搜索摘录、评论和标签。点击卡片跳回原文，点加号加入画布，也能拖到指定位置。浏览素材不会改动画布。
- **对照多篇文献**　保留画布，切换 PDF 标签页。批注列表会跟随当前 PDF 更新。选中带来源的图形可以返回相应原文。
- **输入文字**　双击画布空白区域，默认使用手写体。英文采用 Excalifont，中文采用 Xiaolai。可用文字工具更换字体。加入画布的摘录、评论和文献标题跟随当前字体。

## 悬浮阅读

![悬浮画布的空闲透明度设置](docs/floating-zh.png)

点击双矩形图标切换到悬浮画布，PDF 恢复全宽。拖动顶部横条移动窗口，拖右下角调整大小。点击半圆图标调节空闲透明度，默认 70%，可设为 0%–90%。点击指针图标可以穿透画布操作下方的 PDF。返回分屏后仍可撤销之前的绘图操作。

悬浮画布只覆盖 Zotero 主窗口内的 PDF 阅读区。需要单独的窗口时，可以在画布菜单中切换。不打开 PDF 也能画，在文献库点击“新建笔记”旁的 Excalidraw 图标即可。

## 保存与分享

画布自动保存为标准的 `.excalidraw` 附件。点击时钟图标可以预览历史版本、恢复或另存副本。历史和恢复草稿只保存在当前设备的 Zotero 配置目录。需要保留这些版本时，请同时备份配置目录。

分享画布会一并分享内嵌图片、摘录、评论和来源信息。换到另一个文献库时，原文链接可能失效。编辑器和字体可离线使用，全新安装默认关闭本机 MCP 连接。

本插件独立开发，使用 [Excalidraw](https://excalidraw.com/) 编辑器，集成到 [Zotero](https://www.zotero.org/)。本仓库提供安装包、更新清单和使用说明，第三方许可声明随安装包提供。
