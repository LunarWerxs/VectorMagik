<a href="https://vectormagik.lunarwerx.com/"><img src="docs/readme.webp" alt="VectorMagik: pictures in, clean vectors out" width="100%"></a>

# VectorMagik

An image vectorizer that turns PNG and JPEG logos, artwork, pixel art and photos into clean SVG, PDF or EPS. On Windows, on a Mac, or right in your browser.

**[Windows](https://github.com/LunarWerxs/VectorMagik/releases/latest/download/VectorMagik-windows-x64-setup.exe)** · **[macOS](https://github.com/LunarWerxs/VectorMagik/releases/latest/download/VectorMagik-macos-universal.zip)** · **[Use it in your browser](https://vectormagik.lunarwerx.com/app/)** · [Website](https://vectormagik.lunarwerx.com/)

[![Release](https://img.shields.io/github/v/release/LunarWerxs/VectorMagik?sort=semver&color=2e7df6)](https://github.com/LunarWerxs/VectorMagik/releases) [![Stars](https://img.shields.io/github/stars/LunarWerxs/VectorMagik?color=f6b02e)](https://github.com/LunarWerxs/VectorMagik/stargazers) [![Discord](https://img.shields.io/badge/Discord-join_the_community-5865F2?logo=discord&logoColor=white)](https://discord.gg/PsWpeNUzhk)

## TL;DR

- **It picks the settings.** A logo, pixel art and a photo are each traced their own way.
- **Clean shapes.** Circles come out as circles and straight lines come out straight.
- **Fix it by hand.** Drag a node, round a corner, delete or merge shapes. Ctrl+Z undoes anything.
- **Opens design files too:** Photoshop, Illustrator, PDF, EPS and SVG, looking the way they should.
- **Whole batches.** Drop in several pictures at once.
- **Private.** Your pictures never leave your computer. It counts its use anonymously: [what it sends](https://vectormagik.lunarwerx.com/privacy/).
- **Free for personal use.** Work use is US$9 a month per person.

<img src="docs/demo.gif" alt="VectorMagik tracing an icon, an illustration and a photo, then saving" width="100%">

<img src="docs/zoom-compare.png" alt="A logo at six times its size: the picture is jagged, the vector is smooth" width="100%">

## Download

**[VectorMagik for Windows (x64)](https://github.com/LunarWerxs/VectorMagik/releases/latest/download/VectorMagik-windows-x64-setup.exe)**: open it and press *Install*; it installs for you alone, needs no administrator rights, updates itself in one click when a new version is out, and Settings > Apps uninstalls it. Or take the **[portable zip](https://github.com/LunarWerxs/VectorMagik/releases/latest/download/VectorMagik-windows-x64.zip)**: unzip it anywhere and run `VectorMagik.exe`, nothing installed. Windows may warn about an unrecognised app the first time; choose *More info* then *Run anyway*.

**[VectorMagik for macOS](https://github.com/LunarWerxs/VectorMagik/releases/latest/download/VectorMagik-macos-universal.zip)** (Apple Silicon and Intel, macOS 11 or newer): unzip it and move `VectorMagik.app` to Applications. It is signed by LUNARWERX LLC and notarized by Apple: the first time, macOS asks whether to open it, and *Open* starts it. The command line, `vectormagik-cli`, sits beside it.

**The engine alone**, for an AI assistant or a script, without the window: [Windows](https://github.com/LunarWerxs/VectorMagik/releases/latest/download/VectorMagik-engine-windows-x64.zip) · [macOS](https://github.com/LunarWerxs/VectorMagik/releases/latest/download/VectorMagik-engine-macos-universal.zip) ([how](#for-ai-assistants-mcp)).

No download? **[Open VectorMagik in your browser](https://vectormagik.lunarwerx.com/app/)**: the same app, on your own computer. The desktop app adds working with no internet at all, the command line and pictures up to 100 megapixels (50 in a tab); on Windows, dragging the file straight out of the window.

## What it does

<table>
<tr>
<td width="50%"><img src="docs/overlay.png" alt="The Windows app with a logo traced and its curve nodes shown" /></td>
<td width="50%"><img src="docs/side-by-side.png" alt="A photograph and its vector side by side" /></td>
</tr>
<tr>
<td><b>Every node, yours to edit.</b> Click a corner to round it (Tiny, Tight, Medium or Wide), drag a node to move it, right-click to put it back or delete it (keeping the shape if you like).</td>
<td><b>Logos, pixel art and photos.</b> Each kind gets its own tracing, with the colors taken from the pixels themselves.</td>
</tr>
</table>

- **Simplify** removes nodes while the picture stays the same; drag it all the way and circles still come out round.
- **Shapes**: select shapes to delete them (a background, say) or merge two shades into one.
- **Colors and background**: merge the tracing down to 1 to 64 colors, or flatten transparency onto a color.
- **Stickers**: a die-cut outline with a white rim and an optional shadow.
- **Save** SVG, PDF or EPS at any size, or drag the file straight out of the window.
- **Vector and Photoshop files** open as they look: a PDF, Illustrator, EPS or SVG file keeps its text, pictures and gradients, a Photoshop file every visible layer, and a file with several pages lets you pick one.
- **Batches**: drop several files at once and they all convert with the same settings.
- **36 languages**: the app starts in your system's language, Russian, Japanese or Arabic among them, and Appearance switches it.

## Command line

<details>
<summary>Convert from a script</summary>

`vectormagik-cli.exe` in the same folder does the same work without a window:

```text
vectormagik-cli picture.png -o picture.svg --category auto --quality auto --simplify auto
```

The app's own chain is `--category auto --quality auto --sharpen on --simplify auto --corners on --regularize 0.8 --straighten auto --primitives on --gradients on --stack on`. Run it with `--help` for every option.

</details>

## For AI assistants (MCP)

<details>
<summary>Connect it to Claude and others</summary>

The same program is an [MCP](https://modelcontextprotocol.io) server: started with `--mcp`, it lets an AI assistant trace pictures on your computer. Download [the engine alone](#download) (or use the one beside the app) and add it to your assistant. In Claude Code:

```text
claude mcp add vectormagik -- /path/to/vectormagik-cli --mcp
```

In Claude Desktop, Cursor and other clients, the server's entry is:

```json
"vectormagik": { "command": "/path/to/vectormagik-cli", "args": ["--mcp"] }
```

The assistant gets three tools:

- **vectorize**: trace a picture and save it as SVG, PDF, EPS, AI, DXF, EMF or PNG, with the app's Auto settings unless it asks for others, and see a picture of the result. Vector files (SVG, PDF, AI, EPS) are converted as they are or traced.
- **inspect**: a file's size, transparency and colours, and the image type and quality Auto would choose.
- **view**: any picture or vector file as an image the assistant can look at.

It runs only on your computer, reads and writes the files it is given, and never goes online.

</details>

## What VectorMagik is

<details>
<summary>The longer description</summary>

VectorMagik is a raster to vector converter: PNG to SVG, JPEG to SVG, WebP to SVG, and pictures to PDF or EPS. It runs as a desktop app, as a WebAssembly app in the browser, from the command line and through an MCP server. It is made by [LunarWerx Studios](https://lunarwerx.com), an independent software studio.

</details>

## Licence

Free for personal, non-commercial individual use under the [VectorMagik Software License](LICENSE) (Proprietary — All Rights Reserved). Commercial, business, freelance, or organizational use needs a license, US$9 a month per seat: [buy one on the site](https://vectormagik.lunarwerx.com/#license) and paste its key into the app's License card.

Required Notice: Copyright (c) 2026 LunarWerx.
