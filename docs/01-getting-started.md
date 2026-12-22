# Getting started

<div align="center"><img src="images/reading.png" width="640" alt="A Markdown file open in Reading mode, with the mode and Save buttons in the top toolbar"></div>

1. Install DopusWorX (see the main README), then open any supported file in the
   Directory Opus viewer pane or the pop-out viewer window. Each kind of file
   opens in a view made for it: Markdown as a rendered page, code in a
   highlighted editor, a CSV as a grid, HTML as its own page, an `.epub` as a
   book you turn a page at a time, a PDF as its pages, and a binary file in
   the hex inspector. The pane shows PDFs in place of Opus's own PDF preview;
   to give them back, untick **Pane** for PDF in Settings, File types and
   press **Apply file associations**. See
   [File types and views](02-file-types.md) for the full list. The pop-out
   window has a subtle translucent button in its top-right corner that toggles
   full screen; the icon switches between expand and collapse arrows to show
   the current state. F11 does the same thing from the keyboard.
2. For a Markdown file, switch between **Reading**, **Live** and **Source** in the
   top toolbar. Click Source again for the split preview. You can set which of
   these a Markdown file opens in by default.
3. Edit in Live or Source and save with the toolbar Save button, or turn on
   auto-save. Save As and Save a Copy are on the Save menu. Turn on spell check
   in Settings (General, Language) if you want misspelled words underlined
   while you type.
4. Right-click anywhere for the context menu. It works with the mouse, the
   keyboard (arrow keys to move, Enter to choose, Escape to close) and a press
   and hold on a touchscreen. On a Markdown file it also offers Set banner image,
   which searches for a picture and sets it as the note's banner for you. Press
   **F1** at any time (or **?** in Reading mode) for the keyboard shortcut guide;
   it is also on the right-click menu.
5. Move between the files you have opened with the mouse back and forward buttons,
   or Ctrl+Alt+Left and Ctrl+Alt+Right, the same way a browser does.
6. Open **Settings** (the gear icon) to choose a palette, set fonts and spacing,
   pick the interface language (English or 简体中文), pick the spell-check
   dictionaries, adjust the Mermaid diagram options, pick which view Markdown
   opens in, set how e-books and PDFs look and read, customise the toolbar,
   map which file types open in DopusWorX, and, on the General tab under
   **Advanced**, pick which
   graphics card the viewer renders on (handy on a laptop that has both an
   integrated and a dedicated GPU; this one takes effect the next time DopusWorX
   starts rather than straight away). Under that setting DopusWorX shows which card
   it is drawing on right now, so you can see what Auto chose or check that your
   choice took hold. Changes take effect when you press **Apply**; if you close
   the dialog with changes you have not applied, it asks before discarding them.
   The one exception is the file-type grid: its tick boxes and custom types only
   take effect when you press **Apply file associations**, and any you have not
   applied are dropped quietly when you close. The **About** tab also has a
   **Check for updates** button and an **Install update** button, which stays
   greyed out until a check finds a newer release. Click it and DopusWorX downloads, verifies, and
   installs the update for you, so you do not need to download and run the installer yourself.
   After them, **What's new in this version** shows the latest release's notes in a box
   in this window, so you can read what changed after updating without going to the
   release page. On the latest version the box has the notes, **Release page** and
   **Close**; when a newer version is out it is the usual box, with the button to install it.
   DopusWorX also checks for a new release on its own shortly after it starts. When one is
   waiting it puts a small dot on the **About** tab and shows a slim notice at the top of
   Settings the first time; dismiss the notice and it stays gone for that version. Installing
   is still up to you: the automatic check only tells you an update is there.

<div align="center"><img src="images/settings-dialog.png" width="560" alt="The Settings window on the Appearance tab, with the tabs along the top, the section ribbon down the left, and the Apply and Close buttons at the bottom"></div>

## Finding your way around Settings

There are seven tabs. **Appearance** holds the palette, the colours, the fonts and
the shape of the page. **General** holds the interface language and spell check,
how files open and save, the Source and Binary views, and the toolbars.
**Markdown** holds how a markdown document renders, along with its images,
diagrams, maths and table of contents. **Books** holds how e-books and PDFs look
and read: the type, the paragraphs, the page colour, line length and margins,
how pages turn, footnotes, your place and reading progress, and the page colour
for PDFs, with a sample page that shows each change as you make it.
**File types** is the grid of extensions, **Help** lists these help pages, and
**About** is the version, the update check and the credits.

The first four tabs list their sections in a ribbon down the left, every name
carrying the section's glyph and how many settings are in it, so a tab you have
not opened reads as a list of what is on it. Click a name and that section opens in the box
beside it; a tab starts on its first section. Two buttons at the top of the
ribbon place every section at once (**Expand**) or go back to one at a time
(**Collapse**), and they act on every tab rather than only the one you are on.
The button beside them folds the ribbon down to its glyphs, which it also does on
its own in a window narrower than about 940 pixels.

If you know the setting but not where it lives, type it into **Find a setting**
at the top of the dialog. It searches every tab at once and leaves each result
under its own section heading, so you can see what a setting sits next to.

The **Help** tab has a card for each help page. Click one and the page opens in
a DopusWorX window, from the copy installed with DopusWorX, so it needs no
internet connection. It opens in Reading view and cannot be changed or saved
over, and its links to the other help pages work there too. The globe button on
a card opens the same page on GitHub in your browser instead. A line under the
cards says DopusWorX does not open or unlock copy-protected books, and links
to the E-books page, which says why. On every other
tab but About, the foot of the window, between **Reset all fields** and
**Close**, has a small **Help** group naming the pages that cover that tab;
in a narrow window it folds to a single **Help** link, then goes.

A setting that was not in your last version is marked. The row carries a small
**NEW** stamp, and the same thing shows as a dot on its section in the ribbon
and on the tab above that, so a new setting can be found without opening every
section to look for it. A mark stays put for as long as the window is open, so
it is still there while you read the row it is on, and it is gone the next time
you open Settings.

## Interface language

DopusWorX runs in English or Simplified Chinese, settings and viewer alike,
right-click menu and F1 shortcut guide included. Pick it under **General**,
**Language**, in the **Interface language** dropdown: *Match Windows*,
*English* or *简体中文*. *Match Windows* picks Simplified Chinese on a
Simplified Chinese copy of Windows and English otherwise. The two flags at the
top right of the Settings header are a shortcut for the same setting; a click
sets the language and applies on the spot, no restart.

## Cloud storage files

A file in cloud storage such as OneDrive or Google Drive can sit as "online-only"
rather than downloaded. From Opus 13.18 the viewer pane by default no longer
downloads an online-only file. It shows the shell's icon or thumbnail in place of
the contents, so the file does not reach DopusWorX while it is online-only.

Turn on **Preferences > Viewer > Viewer Pane > Allow download of files from cloud
storage** in Opus. With that option on, the viewer pane downloads the file before
showing it, so it can reach DopusWorX.

If the file comes down and the pane still shows the icon, select another file and
then this one again.

A link or an embed in a note does not download an online-only file just to show
it in DopusWorX either; see [Opening links](03-editing.md#opening-links).

## More

- [File types and views](02-file-types.md): what each kind of file does.
- [Editing](03-editing.md): modes, the formatting toolbar, find and replace, saving.
- [Maths](04-maths.md): LaTeX, AsciiMath, the symbol panel and macros.
- [Diagrams](08-mermaid.md): Mermaid flowcharts, sequence, class, state and more.
- [CSV grids](05-csv.md): sorting, editing, filtering, freezing and more.
- [Context menus](06-context-menus.md): the right-click menus, by mouse, keyboard or touch, and the Save menu.
- [Palettes](07-palettes.md): the built-in palettes, the Directory Opus palette and the Appearance settings.
- [Binary inspector](09-binary-inspector.md): the hex view, the data inspector and the opt-in byte editor.
- [E-books](10-ebooks.md): the EPUB book view, title page, contents and chapter pill.
- [PDFs](11-pdf.md): where PDFs open, the page pill, zoom and fit, find, links, page colour and printing.
