# Excalidraw for Zotero

[Download the plugin](https://github.com/jeremyliew7/Excalidraw-for-Zotero/releases/latest)  |  [简体中文](README.zh-CN.md)

Read a paper and draw next to it. Turn a highlight or a figure into an editable canvas, then jump from the drawing back to the exact passage.

![An Excalidraw canvas and its source passage side by side in Zotero](docs/reading.png)

## Install and update

1. Download the **.xpi** file from the [latest release](https://github.com/jeremyliew7/Excalidraw-for-Zotero/releases/latest). Leave the file intact.
2. Open **Tools → Plugins** in Zotero 10. Click the gear and choose **Install Plugin From File…**.
3. Select the downloaded file and confirm the installation.

The plugin targets Zotero 10.0.x. The Windows build has been tested on Zotero 10.0.10. Other platforms are unverified.

**Coming from a local preview through 0.7.0?** Save and close your drawings, disable the earlier plugin in Zotero, then install this release once. The public version has a new plugin ID. Keep your drawings and profile in place. The public version can read your existing attachments and local version history.

Future releases use Zotero’s built-in updater. Choose **Check for Updates** in the plugin manager or leave automatic updates enabled. Zotero must be able to reach GitHub Releases. The [update manifest](https://github.com/jeremyliew7/Excalidraw-for-Zotero/releases/latest/download/updates.json) is for Zotero. Only the XPI needs to be installed.

## Start with a PDF

- **Open a canvas.** Click the Excalidraw icon in the PDF toolbar. The drawing opens alongside the paper. Click again to hide it. Zotero remembers the last canvas used with that PDF.
- **Collect evidence.** Click the books icon to browse annotations from the active PDF. Search excerpts, comments and tags. Click an entry to see the original, use **+** to place a copy, or drag it into position. Browsing leaves the canvas untouched.
- **Compare papers.** Switch PDF tabs while keeping the same drawing open. The annotation list follows the active PDF. Select a linked object to return to its source.
- **Draw and write.** Double-click an empty area to type in the default handwriting style. Use the Excalidraw text tool to change fonts. Imported excerpts, comments and titles follow the current text font.

## Float over the page

![Adjusting the idle transparency of a floating canvas](docs/floating.png)

Select **Float canvas** to restore the full PDF width. Drag the top grip to move and the lower corner to resize. The half-shaded circle controls idle transparency from 0% to 90%, with 70% as the default. The pointer button lets clicks pass through to the PDF. Dock the drawing again without resetting undo history.

The panel floats inside the PDF reader in Zotero’s main window. For a separate window, use the canvas menu. To draw without a PDF, use the Excalidraw button next to **New Note** in the library.

## Saving and sharing

Your drawing saves as a standard `.excalidraw` attachment. Use the clock to preview a previous version or restore a copy. Local history and recovery drafts stay in this Zotero profile. Back up the profile as well as the library if you need those versions.

Sharing the file shares its embedded images, excerpts, comments and reference metadata. Links may stop working in another library. The bundled editor and fonts work offline. The optional local MCP connection is off on new installations.

This is an independent integration. [Excalidraw](https://excalidraw.com/) and [Zotero](https://www.zotero.org/) are separate projects. This repository distributes the installer, update manifest and user guides. Third-party notices are included in the installer.
