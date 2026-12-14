<h1 align="center"><img src="docs/icon.png" width="34" height="34" alt=""> Excalidraw for Zotero</h1>

<p align="center">Draw beside a PDF. Drag in a figure. Jump from your sketch back to the exact annotation.</p>

<p align="center">
  <strong><a href="https://github.com/jeremyliew7/Excalidraw-for-Zotero/releases/download/v0.7.3/Excalidraw-for-Zotero-0.7.3.xpi">Download v0.7.3</a></strong>
  | <a href="https://github.com/jeremyliew7/Excalidraw-for-Zotero/releases/download/v0.7.3/Transformer.excalidraw">Editable example</a>
  | <a href="README.zh-CN.md">中文</a>
</p>

![Zotero showing Attention Is All You Need beside a hand-drawn diagram of how a Transformer translates the next word](docs/reading.png)

## Try it with a paper

1. **Install the plugin.** In Zotero 10.0.x, open **Tools → Plugins**. Click the gear, choose **Install Plugin From File…** and select the [XPI](https://github.com/jeremyliew7/Excalidraw-for-Zotero/releases/download/v0.7.3/Excalidraw-for-Zotero-0.7.3.xpi).
2. **Open a PDF.** Click the purple Excalidraw icon in the reader toolbar. A canvas opens beside the page. Double-click to write, or use the pen to sketch. **Right-drag to pan** without switching tools. Right-click to open the menu. Click the icon again to hide the canvas.
3. **Bring in a highlight.** Click the books icon with the annotation count. Drag a highlight or an area annotation onto the canvas. Select it and choose **Sources → Open source** to return to the passage.

**Try the diagram above.** Download the [Transformer canvas](https://github.com/jeremyliew7/Excalidraw-for-Zotero/releases/download/v0.7.3/Transformer.excalidraw), drag it onto a library item, then double-click the attachment. Try changing “The cat sleeps” to another sentence. All 21 labels are editable. The file includes the illustration but omits the paper and library links. Add a highlight from your own PDF to try the jump back.

## Keep the formula and your explanation together

Here, the boxed equation on page 4 becomes an image on the canvas. Its comment comes along as editable text. Write one question for each of Q, K and V to explain what the equation does.

![Equation 1 in the PDF, the same equation on an Excalidraw canvas, and the annotation list with its image preview](docs/materials.png)

**Materials** follows the active PDF. Search excerpts, comments or tags. Use **+** to place a copy, or the target icon to find one already on your canvas. Hold **Shift** while dragging to place another copy. Later edits in Zotero refresh the list and leave your drawing intact.

## Give the page its full width

Choose **Float canvas** and drag the top grip to move it. Use the half-shaded circle to adjust idle transparency from 0% to 90% (default 70%). The canvas fades when you pause and comes back when you return.

![A floating canvas fading to reveal the multi-head attention diagram underneath, then returning to full opacity](docs/floating.gif)

Use **Click through to the PDF** to select text beneath the canvas. Drag the corner to resize, or dock it again and keep your undo history. [View the still image](docs/floating.png)

## Find your way back, in either direction

<table>
<tr>
<td width="63%" valign="top">
<strong>From a sketch to the paper</strong>
<p>Select a linked object to see the paper, page and your notes. Choose <strong>Open source</strong> to jump straight to the annotation.</p>
<img src="docs/origin.png" alt="Source panel for the equation with a page number and a personal note">
</td>
<td width="37%" valign="top">
<strong>From a paper to your sketches</strong>
<p>Click a thumbnail in the item pane to reopen a linked canvas.</p>
<img src="docs/backlinks.png" alt="Two different canvases linked to one Zotero item, each with a thumbnail">
</td>
</tr>
</table>

**Comparing papers?** Select 2–50 items or PDFs, right-click and choose **Create canvas from selected items…**. Group the methods you want to compare. Select a paper on the canvas before opening split view to read its PDF. The same drawing can stay open as you switch papers.

## Turn a sketch into a note, or revisit an earlier draft

<table>
<tr>
<td width="63%" valign="top">
<strong>Write in Zotero</strong>
<p>In the canvas menu, choose <strong>Canvas to note…</strong> or select part of the drawing first. Include the image, editable text and citations you need.</p>
<img src="docs/note.png" alt="A Zotero note preview with the Transformer sketch and options for text and citations">
</td>
<td width="37%" valign="top">
<strong>Keep a version</strong>
<p>Open the clock to preview, restore or save a copy of an earlier drawing.</p>
<img src="docs/history.png" alt="Local history with a preview and buttons to restore or save a copy">
</td>
</tr>
</table>

<details>
<summary><strong>Where do drawings and recovery drafts live?</strong></summary>

Drawings autosave as standard `.excalidraw` attachments. Use the button next to **New Note** in your library to start without a PDF. Open a drawing in a tab or move it to a separate window.

Local history keeps up to 20 versions per canvas in your Zotero profile. If unsaved changes are found after an interruption, preview the draft before deciding whether to restore it. Back up the profile as well as the library to keep local history.

The editor and handwriting fonts (Excalifont and Xiaolai) work offline. The optional local MCP connection is off on fresh installs. A shared canvas may contain embedded images, text, comments and source metadata. Links depend on access to the original Zotero library.

</details>

<details>
<summary><strong>Compatibility, updates and older previews</strong></summary>

Designed for Zotero 10.0.x. Tested on Windows with Zotero 10.0.10. Other platforms are unverified.

If you have 0.7.1 or later, open **Tools → Plugins → gear → Check for Updates**. Zotero checks all eligible plugins. With **Update Plugins Automatically** enabled and the plugin set to **Default**, the new version installs during this check. To update only this plugin, install the newer XPI from the same menu.

Zotero needs access to [GitHub Releases](https://github.com/jeremyliew7/Excalidraw-for-Zotero/releases/latest). The [update manifest](https://github.com/jeremyliew7/Excalidraw-for-Zotero/releases/latest/download/updates.json) is read automatically.

For a local preview through 0.7.0, save and close drawings, disable the preview plugin, then install the public XPI once. The plugin ID changed. Keep your existing attachments and profile.

</details>

---

These Zotero screenshots show [*Attention Is All You Need*](https://arxiv.org/abs/1706.03762) by Vaswani et al. (2017), including Figure 2 and Equation 1. The translation sketch is a simplified teaching example made for this guide.

An independent integration of [Excalidraw](https://excalidraw.com/) and [Zotero](https://www.zotero.org/). The Excalidraw icon belongs to the Excalidraw project. Third-party notices are included in the installer.
