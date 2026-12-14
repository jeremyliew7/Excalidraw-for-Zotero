<h1 align="center"><img src="docs/icon.png" width="34" height="34" alt=""> Excalidraw for Zotero</h1>

<p align="center">在 PDF 旁画出自己的理解。拖入一张截图，回看时从图上跳回原文。</p>

<p align="center">
  <strong><a href="https://github.com/jeremyliew7/Excalidraw-for-Zotero/releases/download/v0.7.3/Excalidraw-for-Zotero-0.7.3.xpi">下载 v0.7.3</a></strong>
  | <a href="https://github.com/jeremyliew7/Excalidraw-for-Zotero/releases/download/v0.7.3/Transformer.zh-CN.excalidraw">可编辑示例</a>
  | <a href="README.md">English</a>
</p>

![在 Zotero 里阅读《Attention Is All You Need》，右侧用一张手绘图解释 Transformer 如何预测下一个词](docs/reading-zh.png)

## 拿一篇论文试试

1. **安装插件**　在 Zotero 10.0.x 中打开 **工具 → 插件**，点齿轮，选择“从文件安装插件”，选中下载的 [XPI 文件](https://github.com/jeremyliew7/Excalidraw-for-Zotero/releases/download/v0.7.3/Excalidraw-for-Zotero-0.7.3.xpi)。
2. **边读边画**　在 PDF 顶部点紫色的 Excalidraw 图标。双击右侧画布的空白处写字，或用画笔连出思路。**按住右键拖动** 即可平移画布，单击右键仍能打开菜单。再点一次图标就能收起画布。
3. **试一次回跳**　点带数字的书本图标，把一条高亮或区域截图拖进画布。选中它，点 **来源与理解 → 打开原文**，回到对应的批注。

**想直接改上面这张图？** 下载 [Transformer 中文示例](https://github.com/jeremyliew7/Excalidraw-for-Zotero/releases/download/v0.7.3/Transformer.zh-CN.excalidraw)，拖到 Zotero 的文献条目上，再双击附件。图中 21 处文字都能改，可以先给小猫换个例句。示例内嵌插图，未附论文 PDF 和原文链接。拖入自己文献库里的批注就能体验回跳。

## 把公式和自己的理解放在一起

左边是论文第 4 页。把框选的公式拖到画布上，截图会带上可以继续编辑的评论。再给 Q、K、V 各写一个问题，下次看图就能回想起每一步在做什么。

![PDF 中的公式、画布上的 Q K V 手写笔记和右侧带截图预览的批注列表](docs/materials-zh.png)

**素材** 自动列出当前 PDF 的批注，支持搜索摘录、评论和标签。点加号放入画布，点定位图标找到已经放过的内容。按住 **Shift** 拖动可以再放一份。原批注改动时，列表会刷新，画布上的笔记保持原样。

## 读到大图时，让画布浮起来

点 **悬浮画布**，PDF 恢复全宽。拖动顶部横条移动窗口，拖右下角调整大小。点半圆图标设置空闲透明度，默认 70%，可调范围为 0%–90%。停笔后画布淡出，鼠标移回时恢复清晰。

![调整空闲透明度，露出下方的多头注意力原图，再回到画布](docs/floating-zh.gif)

点指针图标可以穿透画布，直接选中下方的 PDF 文字。切回分屏后，之前的绘图操作仍然可以撤销。[查看静态图](docs/floating-zh.png)

## 从画布找原文，从文献找画布

<table>
<tr>
<td width="63%" valign="top">
<strong>这条笔记从哪来？</strong>
<p>选中有关联的图形，查看论文标题、页码和自己的理解。点击“打开原文”回到那条批注。</p>
<img src="docs/origin-zh.png" alt="第 4 页公式对应的来源面板与个人笔记">
</td>
<td width="37%" valign="top">
<strong>这篇论文画过哪些图？</strong>
<p>在文献库选中条目，从右侧缩略图打开关联画布。</p>
<img src="docs/backlinks-zh.png" alt="同一篇论文关联了两张不同画布">
</td>
</tr>
</table>

**要对照多篇论文？** 选中 2–50 条文献或 PDF，右键选择“用所选文献新建画布”。把想比较的方法摆在一起。选中其中一篇再分屏，就能打开它的 PDF。切换论文时可以一直用同一张图。

## 写进 Zotero 笔记，保留推敲过程

<table>
<tr>
<td width="63%" valign="top">
<strong>把整张图或选区转成笔记</strong>
<p>打开画布菜单，选择“画布转为笔记”。也可以先选中一部分，按需附上可编辑文字和文献引用。</p>
<img src="docs/note-zh.png" alt="画布转为 Zotero 笔记的预览，可选择附上文字和引用">
</td>
<td width="37%" valign="top">
<strong>回看之前的版本</strong>
<p>点时钟图标预览旧稿，可以恢复，也可以另存为副本。</p>
<img src="docs/history-zh.png" alt="本地版本历史和恢复、另存为副本选项">
</td>
</tr>
</table>

<details>
<summary><strong>画布和恢复草稿存在哪里？</strong></summary>

画布自动保存为标准的 `.excalidraw` 附件。没有打开 PDF 时，也可以点文献库“新建笔记”旁的按钮新建画布，在标签页或独立窗口里编辑。

每张画布在本机的 Zotero 配置目录中最多保留 20 个历史版本。异常退出后，如果发现未保存的草稿，可以先预览再决定是否恢复。需要保留本机历史时，请同时备份配置目录和文献库。

编辑器和手写字体都能离线使用，英文采用 Excalifont，中文采用 Xiaolai。全新安装时，本地 MCP 连接默认关闭。分享画布前请检查内嵌图片、摘录、评论和来源信息。其他文献库中的用户可能无法打开原文链接。

</details>

<details>
<summary><strong>适用版本、更新与预览版迁移</strong></summary>

适用于 Zotero 10.0.x。已在 Windows 的 Zotero 10.0.10 上验证，其他平台尚未实测。

已安装 0.7.1 或更新版本时，打开 **工具 → 插件**，点右上角齿轮，选择 **Check for Updates**（检查更新）。Zotero 会检查所有支持更新的插件。勾选 **Update Plugins Automatically** 且插件使用默认设置时，发现新版就会自动安装。只想升级这个插件时，也可以在同一菜单选择 **Install Plugin From File…**，安装新版 XPI。

更新需要能访问 [GitHub Releases](https://github.com/jeremyliew7/Excalidraw-for-Zotero/releases/latest)。Zotero 会自动读取[更新清单](https://github.com/jeremyliew7/Excalidraw-for-Zotero/releases/latest/download/updates.json)。

如果以前安装过 0.7.0 或更早的本地预览版，请先保存并关闭画布，停用旧插件，再手动安装一次公开版。公开版更换了插件 ID。保留原有附件和 Zotero 配置目录即可。

</details>

---

演示论文为 Vaswani 等人于 2017 年发表的 [《Attention Is All You Need》](https://arxiv.org/abs/1706.03762)。截图中可见原论文的图 2 和公式 1。翻译示意图为本指南绘制，简化了部分网络结构。

这是独立开发的 [Excalidraw](https://excalidraw.com/) 与 [Zotero](https://www.zotero.org/) 集成插件。图标来自 Excalidraw 项目。安装包内附第三方许可说明。
