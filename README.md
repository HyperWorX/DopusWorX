<h1 align="center">DopusWorX</h1>

<p align="center"><strong>A document viewer and in-place editor that lives inside <a href="https://www.gpsoft.com.au/">Directory Opus</a>.</strong></p>

<p align="center">Markdown, maths, diagrams, code, CSV, HTML and binary files, rendered and editable right in the Opus viewer pane, with e-books and PDFs to read alongside.</p>

<p align="center"><img src="img/hero-anim.gif" alt="DopusWorX in action" width="720"></p>

<p align="center">Windows x64 &nbsp;·&nbsp; needs the Microsoft Edge WebView2 runtime &nbsp;·&nbsp; proprietary, © 2026 HyperWorX</p>

<p align="center"><a href="https://github.com/HyperWorX/DopusWorX/releases/latest"><img src="https://img.shields.io/github/v/release/HyperWorX/DopusWorX?label=release" alt="Latest release"></a> <a href="https://github.com/HyperWorX/DopusWorX/releases"><img src="https://img.shields.io/github/downloads/HyperWorX/DopusWorX/total" alt="Downloads"></a> <a href="https://github.com/HyperWorX/DopusWorX/stargazers"><img src="https://img.shields.io/github/stars/HyperWorX/DopusWorX?style=flat" alt="Stars"></a></p>

---

<p align="center">Get the plugin from the <a href="https://github.com/HyperWorX/DopusWorX/releases">Releases Page</a></p>

<p align="center">DopusWorX runs on an honesty box. If it has made your work easier, you can chip in:</p>

<p align="center"><a href="https://www.buymeacoffee.com/HyperWorX" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="48"></a> &nbsp; <a href="https://github.com/sponsors/HyperWorX"><img src="img/sponsor-button.png" alt="Sponsor on GitHub" height="48"></a></p>

<h3 align="center">Also from HyperWorX</h3>

<p align="center"><a href="https://github.com/HyperWorX/HyperWhisper"><img src="https://raw.githubusercontent.com/HyperWorX/HyperWhisper/main/assets/brand/banner.png" alt="HyperWhisper" width="260"></a></p>

<p align="center">Transcribe and translate audio and video, all on your own machine.</p>

## New in 1.8
- **E-books.** `.epub` files open as a book: a title page, contents, and a page at a time.
- **PDFs.** Its own toolbar, contents, find, zoom and print. On in the pane from the start; untick it in Settings, File types.
- **Links.** Links to files and notes open where they should, and right-click offers every way to open them.

## At a glance
<table>
<tr><td width="50%"><a href="#markdown"><img src="img/g-banner.png" alt="A note in Reading with a banner picture and its contents list"></a><br><b>Markdown</b>: Reading, Live and Source, with a split</td> <td width="50%"><a href="#maths"><img src="img/g-maths.png" alt="Equations drawn from LaTeX in a note"></a><br><b>Maths</b>: LaTeX and AsciiMath, mixed freely</td></tr>
<tr><td><a href="#diagrams"><img src="img/g-diagrams.png" alt="A flowchart and a sequence diagram drawn from text"></a><br><b>Diagrams</b>: Mermaid, coloured to match the page</td> <td><a href="#code"><img src="img/g-code.png" alt="Python code with colour swatches"></a><br><b>Code</b>: around 150 languages, fully editable</td></tr>
<tr><td><a href="#csv"><img src="img/g-csv.png" alt="A CSV file as a sorted, filtered grid with a cell being edited"></a><br><b>CSV</b>: an editable grid that saves back clean</td> <td><a href="#html"><img src="img/g-html.png" alt="A styled web page rendered in the pane"></a><br><b>HTML</b>: the page itself, with its source beside it</td></tr>
<tr><td><a href="#books-and-pdfs"><img src="img/g-book.png" alt="A book's title page with its cover and contents"></a><br><b>Books</b>: EPUB, a page at a time</td> <td><a href="#books-and-pdfs"><img src="img/g-pdf.png" alt="A PDF report with its contents list open"></a><br><b>PDFs</b>: read in the pane, with contents and find</td></tr>
<tr><td><a href="#palettes"><img src="img/g-palettes.png" alt="One note shown in twelve palettes"></a><br><b>Palettes</b>: 34 built in, or make your own</td> <td><a href="#settings"><img src="img/g-settings.png" alt="The Settings dialog"></a><br><b>Settings</b>: every option explained where you set it</td></tr>
</table>

## Markdown
- **Reading** is the finished page, **Live** renders as you type, **Source** is the raw text with a split preview.
- Formatting toolbar, find and replace, a contents list that keeps itself current, folding and spell check.
- GitHub-flavoured Markdown with footnotes, task lists, `[[wiki links]]`, embeds and banner pictures.
<table><tr><td width="33%"><img src="img/views-reading.png" alt="Reading view"><p align="center">Reading</p></td>
<td width="33%"><img src="img/views-live.png" alt="Live view with the marks shown on the caret line"><p align="center">Live</p></td>
<td width="33%"><img src="img/views-split.png" alt="Source split with the live preview"><p align="center">Source split</p></td></tr></table>

<details><summary>More on Markdown</summary>

- Live shows a line's formatting marks only while the caret is on it. Click Source a second time for the split; drag its divider, and link or unlink the scrolling. Choose the view a Markdown file opens in under Settings (**Open markdown in**). Each file's last view is remembered always, never, or for five minutes up to a year.
- The toolbar runs from bold and headings to lists, quotes, code and tables. Find and replace has case, whole word and regex; undo has a history list; a word, character and line count sits under the toolbar. In Source the fold marker sits beside the line; in Live a chevron appears next to a heading when you hover it.
- Spell check skips code, links and URLs. English (US) is built in; more than fifty other dictionaries download once and stay offline. Your own words cover their plurals and possessives. Obsidian syntax works: `[[note#heading]]`, `[[note|alias]]`, `![[note]]` and `![[image.png]]` embeds, and image sizes such as `![alt|400x300|center](path)`, inside table cells too. Definition lists, abbreviations, highlight, and sub and superscript too.
- Add `banner:` to a note's frontmatter and the picture runs across the top. Right-click and choose **Set banner image** to search for a picture and set its crop; the frontmatter is written for you. The right-click menu works by mouse, keyboard or touch, and F1 shows every shortcut. Print or save a note or code file as a PDF in its palette or in black and white.
- The mouse back and forward buttons, or Ctrl+Alt+Left and Right, step through the files the viewer has shown. The full tour is in [Editing](docs/03-editing.md).
</details>

## Maths
- Write **LaTeX** or **AsciiMath**, inline or as a block, and mix the two in one note.
- A symbol panel, click-to-edit equations, and LaTeX to AsciiMath conversion in place.
<details><summary>More on maths</summary>

Each equation's style is worked out on its own, and `$5` stays a price. KaTeX or Temml, eight extra maths fonts, slanted fractions and your own macros. The engine loads only on a note with an equation. The guide is in [Maths](docs/04-maths.md).

</details>

## Diagrams
- A fenced ```` ```mermaid ```` block becomes a flowchart, sequence, class, state, Gantt or any other [Mermaid](https://mermaid.js.org/) diagram.
- With **Match page** a diagram takes its colours from the palette, dark or light.
<table><tr><td width="50%"><img src="img/diagrams-dark.png" alt="A flowchart and a sequence diagram on a dark palette"></td> <td width="50%"><img src="img/diagrams-light.png" alt="The same diagrams on a light palette"></td></tr></table>

<details><summary>More on diagrams</summary>

Click a diagram in Live to edit its source. A broken one shows the reason in its place. The engine loads only on a note that has a diagram. Styling runs from a hand-drawn look to fonts, wrapping and edge shapes. [Diagrams](docs/08-mermaid.md) has live examples of the common types.

</details>

## Code
- Highlighting for around 150 languages, line numbers, indentation guides and a code theme of its own.
- Colour swatches with a picker, coloured diffs, and a code toolbar for comments, line moves and indents.
<details><summary>More on code</summary>

Word wrap, and an active line that can be highlighted and magnified. Drag down the line numbers to select lines; Ctrl+click for more cursors. Comments go in the file's own style. Settings, File types picks each extension's colouring or its whole view, so `.tpl` can open as C++ and `.log` as Markdown. See [File types](docs/02-file-types.md).

</details>

## CSV
- CSV and TSV open as a grid: sort, filter, edit cells, add and delete rows and columns.
- A file you open and save without changes stays byte-for-byte the same.
<details><summary>More on CSV</summary>

Undo and redo, paste blocks of cells, freeze the first column, override the delimiter, and copy the view out as a Markdown table. Column widths, delimiter and zoom are kept per file. See [CSV grids](docs/05-csv.md).

</details>

## HTML
- An HTML file shows as its own page, with a Source view and a split of the two.
- HTML in a note shows too, but a note cannot run a script, send a form or start playing on its own.
<p align="center"><img src="img/html-page-split.png" width="640" alt="A styled weather dashboard page beside its HTML source"></p>

## Binary files
- A hex inspector with a panel that reads the bytes under the cursor as integers and floats.
- Search, jump to an offset, copy as hex or text, and edit bytes if you turn it on.
<p align="center"><img src="img/binary.png" width="640" alt="A SQLite file in the hex inspector, with the data panel reading the page size at offset 16"></p>

<details><summary>More on binary files</summary>

Unsaved byte edits come back after a file switch or a restart. Any file opens this way with **View as hex**. See [Binary inspector](docs/09-binary-inspector.md).

</details>

## Books and PDFs
- An `.epub` opens on its title page, then a page at a time, two side by side on a wide pane.
- A PDF opens with the app's own toolbar, contents, find, zoom and print. On in the pane from the start; untick it in Settings, File types.
<table><tr><td width="50%"><img src="img/book-title.png" alt="A book's title page with its cover and contents"></td> <td width="50%"><img src="img/book-chapter.png" alt="The first page of a chapter, with the chapter pill"></td></tr></table>

<details><summary>More on books</summary>

Pages turn with the keys, the wheel, a swipe or a click in the margin. Footnotes open beside their mark, and your place is kept for each book. The **Books** tab in Settings sets the type, page colour, line length, margins, page turn and reading progress. A book with protected chapters is not shown; one with only protected pictures, sound or fonts opens without them. See [E-books](docs/10-ebooks.md) and [PDFs](docs/11-pdf.md).

</details>

## Links
- A link to a file opens in DopusWorX, in its own program, or in its folder in Opus. Programs and scripts never run.
- Right-click a link for every way to open it; Ctrl+click opens it in a new viewer window.
<details><summary>More on links</summary>

The order is: DopusWorX if it can show the file, otherwise a document opens in its program, and anything else is shown in its folder. Shortcuts never run either. The menu: open here, in a new window or in its program, show in Opus or a new Opus tab, copy the path or the link text. Links to other notes and `[[wikilinks]]` open, `[[note#Section]]` at that heading, and Back takes you to where you were.

</details>

## Palettes
- 34 built-in palettes, dark and light, from Dracula and Nord to the signature ProWorX, GloWorX and NibWorX.
- **Directory Opus** takes your Opus colours and fonts; GitHub Web Light and Dark show a page the way github.com does.
<details><summary>More on palettes</summary>

By default the palette follows the Opus pane background; you can pin one instead. **GitHub Web Light** and **GitHub Web Dark** lay a page out like a github.com README, so you can see it before you push. On the Appearance tab any colour can be set over the palette, down to each heading level, and **Save...** keeps the result as your own theme. [Palettes](docs/07-palettes.md) has a card for each built-in one.

</details>

## Settings
- Seven tabs with a plain note on every option, and **Find a setting** to search them all at once.
- English or 简体中文 throughout, chosen in General, Language, or with the flags in the header.
<details><summary>More on settings</summary>

- The tabs are Appearance, General, Markdown, Books, File types, Help and About, the first four each with a ribbon of its sections. **Toolbars** can slide away until you reach for them, and the formatting buttons can be reordered or hidden.
- **File types** decides which extensions DopusWorX handles: preview in the pane, open on double-click inside Opus, or the Windows association. See [File types](docs/02-file-types.md). **Zoom** from 50% to 300% with Ctrl and the wheel, a trackpad pinch, or **Zoom to** on the right-click menu. Reading and Live share one level, Source keeps its own, a CSV keeps its zoom per file, a PDF opens fitted to the width or at the zoom you left it at, and opening another file goes back to 100%.
- Also there: maths macros and fonts, encoding, picture search folders, auto-save, page padding and margins, gutters and formatting marks.
</details>

## Careful with your files
- **Safe saves.** Each save writes a temporary file and swaps it in, so no file is left half-written.
- **Saved versions.** The last five versions of each file (up to twenty) come back from the right-click menu in Live or Source.
- **No silent overwrites.** A change on disk is checked by content, and you choose: keep, save a copy or reload.
<details><summary>More on safety</summary>

- Auto-save never empties a file that has content. If Opus closes or crashes with unsaved work, a copy is kept under AppData and the edits are there again when you reopen the file.
- A saved version comes back as an unsaved edit, or opens in a window of its own for a look first. A picture on an `http(s)` address shows as a placeholder and makes no request until you allow remote images.
- The updater uses HTTPS only, checks every redirect against the real release hosts, and installs nothing unless its SHA256 matches the published one. Its own registry state is one value, `LastPaneBg` under `HKCU\Software\HyperWorX\DopusWorX`. Other keys change only when you set GPU rendering or Windows file associations.
</details>

## Install
Download **`DopusWorX_v<version>_Setup.exe`** from the [Releases page](https://github.com/HyperWorX/DopusWorX/releases) and run it. It closes Opus, installs the plugin and starts Opus again.

**Requirements:** Windows 10 or later (x64), Directory Opus 13 or later, and the Microsoft Edge WebView2 runtime.

<details><summary>Zip install, silent install, double-click and data folders</summary>

- One UAC prompt, and removing it later is the normal uninstall in Apps & features. If WebView2 is missing, DopusWorX shows a download link in the pane. `DopusWorX_v<version>.zip` on the same page holds the same plugin with plain `Install.cmd` and `Uninstall.cmd` scripts you can read first.
- For a scripted install the setup exe takes `/VERYSILENT`, and the zip scripts take `/silent` or `/quiet`. Windows may show a SmartScreen prompt the first time, as it does for any new unsigned download: More info, then Run anyway.
- Settings, About checks for a new release and can install it for you, through the checks above. To open `.md` files in DopusWorX on double-click, point the Markdown file type's *Left double-click* event at `Show` under **Settings ▸ File types** in Opus (`md markdown mdown mdwn mkd mkdn`). The File types tab in DopusWorX's own Settings can set this up for you.
- Settings live in `%APPDATA%\HyperWorX\DopusWorX\settings.json`, your themes in `%APPDATA%\HyperWorX\DopusWorX\themes\`, and the WebView2 cache in `%LOCALAPPDATA%\HyperWorX\DopusWorX\WebView2\`. The [`samples/showcase/`](samples/showcase/) folder has a few demo notes to open first.
</details>

**Help pages:** [Getting started](docs/01-getting-started.md) · [File types](docs/02-file-types.md) · [Editing](docs/03-editing.md) · [Maths](docs/04-maths.md) · [CSV](docs/05-csv.md) · [Context menus](docs/06-context-menus.md) · [Palettes](docs/07-palettes.md) · [Diagrams](docs/08-mermaid.md) · [Binary inspector](docs/09-binary-inspector.md) · [E-books](docs/10-ebooks.md) · [PDFs](docs/11-pdf.md)

<details><summary>How it is built</summary>

DopusWorX is a native C++ viewer DLL built against the Directory Opus plugin SDK, which is why it works in the viewer pane, the pop-out viewer and QuickShow rather than as a separate window. The Microsoft Edge WebView2 runtime is the surface it draws on. Inside it, CodeMirror and its Lezer grammars drive the source and editing views, markdown-it parses the Markdown, KaTeX and Temml draw the maths, Mermaid draws the diagrams, and typo-js checks spelling against Hunspell dictionaries. The hex inspector, the CSV grid, the book view and the theming are written for DopusWorX.
</details>

<h3 align="center">Support</h3>

<p align="center">DopusWorX runs on an honesty box. If it has earned its place in your day, you can buy me a coffee.</p>

<p align="center"><a href="https://www.buymeacoffee.com/HyperWorX" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="48"></a> &nbsp; <a href="https://github.com/sponsors/HyperWorX"><img src="img/sponsor-button.png" alt="Sponsor on GitHub" height="48"></a></p>

## Licence

Proprietary. Copyright © 2026 HyperWorX. All rights reserved. See
[LICENSE](LICENSE).

Directory Opus is a trademark of GP Software. DopusWorX is an independent plugin,
not affiliated with or endorsed by GP Software.

---

<h3 align="center">Also from HyperWorX</h3>

<p align="center"><a href="https://github.com/HyperWorX/HyperWhisper"><img src="https://raw.githubusercontent.com/HyperWorX/HyperWhisper/main/assets/brand/banner.png" alt="HyperWhisper" width="440"></a></p>

<p align="center"><strong>Transcribe and translate audio and video, then edit it, all on your own machine.</strong></p>

<p align="center">Drop in an interview, a lecture, a podcast or a video. HyperWhisper transcribes it, tells you
who is speaking, timestamps every line, and translates it if you need another language. Then it
hands you an editor with a player wired to the transcript: playback follows the text, and
clicking a line jumps straight to it.</p>

<p align="center">Nothing is uploaded, there is no account and no per-minute billing, and it runs with the
network off.</p>

<p align="center"><strong><a href="https://github.com/HyperWorX/HyperWhisper">Get HyperWhisper</a></strong></p>
