# Context menus

Right-click anywhere in a DopusWorX pane and you get its own menu, built for what you clicked on. The toolbar at the top carries a Save button with its own drop-down for the export and print actions. This page covers both.

The viewer turns off the WebView2 browser menu on purpose, so the menu you see is always the DopusWorX one, never the generic browser entries. Everything below is what actually appears.

## The right-click menu

<div align="center"><img src="images/context-menu.png" width="640" alt="The right-click menu in Reading mode, showing Copy, Set banner image, the Print submenu, View as hex, Select all, the Zoom to submenu, and Keyboard shortcuts"></div>

The menu is built fresh on every right-click, so it only ever lists actions that apply to where you clicked. Two things decide what you get:

- The **mode** you are in: Reading, Live, or Source.
- The **file kind**: a Markdown document, a code or text file, or a CSV / TSV table.

Live, Source, and a code file's Source view are editable surfaces. Reading is read-only, so the editing items (Cut, Paste, Insert, Alignment, Find / Replace) are held back there.

The menu opens below the pointer, or above it when there is not room below, so it is never cut off at the edge of the pane. If the pane is shorter than the menu, the menu is capped to the pane and scrolls, so the entries at the bottom stay reachable without moving the window. The submenus still open alongside it as normal.

### Markdown and document views

These are the items you can see, roughly top to bottom. Not all show at once.

- **Spelling suggestions.** At the very top, only when you right-click a word the spell checker has underlined (spell check on, an editable Markdown surface). Up to five corrections; click one to replace the word. See Spell check in [03-editing.md](03-editing.md).
- **Add to dictionary.** Under the suggestions on an underlined word. Adds the word to your own dictionary so it is no longer marked.
- **Remove from dictionary.** On a word you added to your dictionary earlier. When the word you clicked is another form of the stored entry, such as a plural, the item names the entry instead: **Remove {name} from dictionary**, with the entry in place of {name}.
- **Cut.** Only when you are on an editable surface and have text selected.
- **Copy.** Always present. Click it to copy straight away (the selection if you have one, otherwise the whole document source). Hover the arrow for the longer list:
  - **Selection**, when text is selected.
  - **Table as CSV**, when you right-click a table. Copies that table as CSV, with proper quoting; a task-checkbox cell becomes its `x` / empty state plus any label.
  - **Document as Markdown** copies the raw Markdown source.
  - **Document as HTML** copies the rendered HTML.
  - **Document as Rich text** copies it as formatted rich text, so it pastes with its styling into Word and the like.
  - **Document as Plain text** strips the markup and copies just the words.
- **Paste.** Editable surfaces, and the CSV table view (where it pastes into the grid at the target cell).
- **Insert.** Editable Markdown only. A submenu that gathers the things you drop into a document:
  - **Image...** opens the same image dialog as the editing toolbar's image button. The submenu is Markdown-only because it writes a Markdown image line `![alt](path)`, which is inert anywhere else. Code, HTML, CSV and even LaTeX / TeX source editors do not show it: LaTeX is prose-like for maths but uses `\includegraphics`, not Markdown image syntax.
  - **Table...** opens the same table dialog as the editing toolbar's table button (size grid or Cols × Rows, table position, header row and header column).
  - **Table of Contents** drops a contents block at the top of the document, or refreshes the one already there. It sits between two hidden markers and keeps itself in step as you add, remove or rename headings, so it never goes stale. Its title and numbering follow the Table of contents settings (see [03-editing.md](03-editing.md)).
- **Alignment.** Editable Markdown only. A submenu of **Left**, **Centre**, **Right** and **Justify** that aligns the selection, the table under the caret, or the current line. It wraps the block in an alignment container that renders the same in Reading, Live and export. On a table the wrapper moves the table itself, not just the text in its cells, the same as the table directive's `center` and `right` flags (see Table options in [03-editing.md](03-editing.md)). Picking a new alignment replaces the existing one rather than stacking wrappers; picking the block's current alignment again removes it, and **Left** (the default) always removes it: a clean toggle, never a nest.
- **Find / Replace...** Editable surfaces only. Opens the find panel with the Replace row already showing. In a read-only view use Ctrl+F or the toolbar magnifier instead: find works in every mode, only the menu item is held back.
- **Set banner image...** Markdown documents, in any mode. Opens a search box; type a word, press Enter, and click a result to set it as the note's banner image (it writes the `banner:` frontmatter for you). It searches Wikimedia Commons by default, with Openverse on its own tab beside it; each tab searches only its own source, so if Commons is unreachable, switch to the Openverse tab. Set an Unsplash Access Key in Settings to add Unsplash as a third tab, and the picker then opens on that tab; an Openverse key is optional and only lifts its rate limit. See Set banner image in [03-editing.md](03-editing.md).
- **Go to line...** Source views only (markdown Source, and a code file's Source view), where lines are the visible unit. It opens a small popup; type a line number and press Enter (or click Go) to jump to that line and centre it. Ctrl+G does the same and also works in Live, but the menu leaves the item out there since Live renders blocks and a line number means nothing.
- **Format document.** Code files DopusWorX has a formatter for (JSON, JSONC, JSON5, JavaScript, JSX, TypeScript, TSX, CSS, SCSS, LESS, HTML and YAML), where it pretty-prints the file (the fix for a minified one-line file), and Markdown documents in Live and Source, where it gives the source a conservative tidy-up. Either way it is a normal edit: it marks the file dirty and only reaches disk when you save.
- **Saved versions...** Live and Source, on a saved file. Opens the list of earlier saved versions of the file. See Saved versions in [03-editing.md](03-editing.md).
- **Math.** A single submenu that changes with what is under your cursor. It only appears where maths makes sense (a prose-like file with maths switched on, or a rendered equation you have clicked):
  - On plain text or a selection, it offers **Inline math  $...$** and **Block math  $$...$$**, which wrap the selection (or drop an empty equation at the cursor).
  - With the cursor inside an existing `$...$` or `$$...$$` region, it offers the swaps instead: **Convert to inline** / **Convert to block**, and **Convert to LaTeX** / **Convert to AsciiMath** (labelled for whichever the equation is now). A fenced `am` block only offers the LaTeX / AsciiMath swap.
  - On a rendered equation, even in read-only Reading, you also get **Copy (LaTeX)** and **Copy (AsciiMath)**, which copy the equation in either notation regardless of how it was typed.
- **Copy link address** and **Open link in browser.** Only when you right-click a link. **Copy link address** shows for any real address (web, mailto, tel) but not a bare in-page `#anchor`; it copies the raw href as written. **Open link in browser** only shows for real external http(s) links, and in a PDF for a mailto: link too; it opens them in your default browser.
- **Links to a file on your disk.** In Reading, Live, an embedded note or HTML page, and a PDF, right-clicking a link to a local file (a relative path, a drive path, a network share path, or a `file:///C:/...` link; in a PDF, not a share path) gives its own set in place of Copy link address:
  - **Open in DopusWorX** shows the file in this pane, when DopusWorX can show that kind of file. Back returns to the note.
  - **Open in new window** opens the file in a new viewer window, or a folder in a new Opus tab, the same as Ctrl+clicking the link.
  - **Open with its program** opens an ordinary document with the program Windows has for it. Programs, scripts, shortcuts and disk images are never run this way.
  - **Show in Opus** and **Show in a new Opus tab** show the file selected in its folder (a folder link opens the folder).
  - **Copy path** copies the full Windows path; **Copy link text** copies the words of the link (not on a link in a PDF, which has none).

  The menu opens straight away and then greys out anything that cannot work for that file: everything but the two copies when the file is not there, Open in DopusWorX for a kind it cannot show, Open with its program for a program or script. If an action still does not do what you asked, a short note at the foot of the pane says why, for example "Programs and scripts only show in their folder."

  A wikilink gets the same set, in Reading and in Live, acting on the file the link is found to name (for `[[#Heading]]`, the note you are in). A wikilink whose target cannot be found keeps the set with everything greyed but **Copy link text**.
- **Copy image address.** Only when you right-click an image. For a local image, copies the path back to something close to what you wrote in the document, not the internal URL the viewer loads it through, which is useless outside the viewer. External http(s) and data: image addresses are copied unchanged.
- **Open file location.** In a pop-out viewer window only, on a saved file. Opens the file's folder in a new Opus tab with the file selected. In the preview pane the lister already shows that folder, so the item is left out.
- **Print.** For any file with content, whatever view you are in. Clicking it prints the normal way; hovering it opens the two sheets. See [Printing](03-editing.md#printing).
  - **Print / Save as PDF...** The whole document, in the palette you are reading it in, or saved as a PDF through the print dialog. Whatever the file is, the whole of it prints, not the part on screen.
  - **Black and white...** The same document on a plain sheet with none of the palette on it. Rules, borders, ticks and underlines are all still drawn, and a code listing keeps its highlighting in weight and slope. **Ctrl+Shift+P** goes straight to it without the menu.
- **View as hex.** On a saved file, while **Enable the binary inspector** is on (it is by default). Opens the file in the hex inspector so you can see its raw bytes. See [09-binary-inspector.md](09-binary-inspector.md).
- **Select all.** Present everywhere but a PDF. Selects the document text in the live surface.
- **Zoom to.** Always present outside the HTML View (which zooms itself inside its own frame). It opens a submenu of fixed sizes, 50, 75, 90, 100, 125, 150, 175 and 200 percent, plus **Reset zoom**, with the size in use ticked. In a book or a PDF it also has **Fit width** and **Fit page** at the top. It is the same list the level on the zoom pill opens; the pill's minus and plus are not repeated in the menu.
- **Keyboard shortcuts…** Always present. Opens an overlay listing every shortcut, grouped by area. F1 opens the same guide in any mode; ? opens it in Reading. Close with Escape, the × button, or a backdrop click.

#### How the menu shifts by mode

- **Reading** is read-only. No Cut, Paste, Insert, Alignment or Go to line, and no Find / Replace menu item (find itself still works in Reading from the toolbar or Ctrl+F, searching the rendered page). You still get Copy (with the document-as forms), Copy link / image address on a link or image, Copy equation on a rendered equation, Set banner image, the two print commands, View as hex (when **Enable the binary inspector** is on), Select all, Zoom to, and Keyboard shortcuts.
- **Live** and **Source** are editable. The full editing set turns on: Cut (with a selection), Paste, the Insert and Alignment submenus (Markdown only), Find / Replace, Set banner image (Markdown), and the Math insert / convert actions (prose-like files). Go to line is on the Source menu only; in Live use Ctrl+G. Zoom to, View as hex, and Keyboard shortcuts are present in every mode.

<div align="center"><img src="images/context-menu-editing.png" width="640" alt="The right-click menu in Live mode with the Alignment submenu open, showing Cut, Paste, Insert and Find / Replace"></div>

#### How it shifts by file kind

- **Markdown** gets the full Copy submenu (Markdown / HTML / Rich text / Plain text, plus Table as CSV when you right-click a table), the Insert submenu (image, table, Table of Contents), the Alignment submenu, the Math actions, and the two print commands.
- **Code and text** files get a simpler Copy (**Selection** and **Entire document**), plus Find / Replace and Go to line in their Source view (the minified/binary fallback view has neither, since no editor is mounted there), and the two print commands, which print the full syntax-highlighted listing from either view. No Insert. LaTeX / TeX source counts as prose-like for maths, so it gets the Math actions, but not Insert image (which writes Markdown image syntax).
- **CSV / TSV** in the table view gets its own grid actions, below.
- **Books and PDFs** are read-only and have a reading menu of their own, below.
- **Binary files** open in the hex inspector, which carries its own short menu: **Copy** (selection or whole file, as hex bytes or as text), **Find…**, **Go to offset…**, **View as text** to leave the inspector for the normal text view, and **Select all**. With binary editing enabled in settings, the menu also shows **Edit bytes** (or **Stop editing** when editing is active); **Delete** appears while editing mode is on; **Save** appears whenever the file has unsaved changes. No Zoom entry. Any other open file also gets a **View as hex** item in its right-click menu, as long as **Enable the binary inspector** is on (it is by default), so you can inspect the raw bytes of a Markdown document, a CSV, or any other file on demand. See [09-binary-inspector.md](09-binary-inspector.md).

### Books and PDFs

A book and a PDF share one menu, in this order. Anything that cannot work for the file on screen is shown greyed rather than left out, so the menu keeps its shape. On a link inside the page the link items above come first, then this menu.

- **Copy.** A click copies the selection, or with nothing selected the text on the page in a book and the text of every page in a PDF. Hover it for more. In a book, with text selected: **Selection** and **Selection with its source** (the quote, then the book's title, author and chapter); with nothing selected: **Text on this page** and **Title and author**. In a PDF: **Selection** when text is selected, and **Entire document**, the text of every page.
- **Find…** Opens the find bar.
- **Contents** opens the contents drawer. Greyed for a PDF that has no contents of its own, or a locked book.
- **Go to page…** (a PDF) asks for a page number, the same as Ctrl+G. **Go to chapter** (a book) lists the chapters, with the one you are reading ticked; pick one to go to it.
- **Pages** (a book): **Two pages**, **One page** or **One long page**, the same choice as the Pages row in Settings.
- **Page colour** and **Theme**, the same choices as the page colour button on the toolbar (see [10-ebooks.md](10-ebooks.md) and [11-pdf.md](11-pdf.md)). **Palette** is the colours of the rest of the app; the theme is **Auto** (follow Opus), **Light** or **Dark**, and is greyed while a named palette sets it.
- **Zoom to**, with the size in use ticked, and **Fit width** and **Fit page** at the top.
- **Open in new window** opens the file in its own viewer window at the place you are reading. In the preview pane only.
- **Open with its program** opens the file in the program Windows has for it, and **Show in Opus** shows it selected in its folder.
- **Recent books and PDFs**, the books and PDFs on the toolbar's Recent list, with their titles and where you left them.
- **Print**, holding **Print / Save as PDF...** and **Black and white...**, each of which asks first what to print. Greyed while there is nothing to print, for example a locked book.
- **View as hex** (when **Enable the binary inspector** is on).
- **Select all** (a book only, and only the book's text, not the toolbar or the pills; in a PDF it would reach only the pages drawn so far, so use **Copy**, **Entire document**).
- **More settings…** opens Settings at the Books tab.
- **Keyboard shortcuts…**

See [10-ebooks.md](10-ebooks.md) and [11-pdf.md](11-pdf.md).

### CSV and TSV table view

Open a CSV or TSV and the **Table** view shows it as a sortable, editable grid. Right-click a cell and the grid first selects that cell (and its row and column), so the actions act on what you clicked.

<div align="center"><img src="images/context-menu-csv.png" width="640" alt="The right-click menu on a CSV cell, with the clicked cell selected and the grid actions listed"></div>

- **Copy** here lists:
  - **Selected cells**, when you have a block of cells selected. Copies them as tab-separated text, laid out as they sit on screen.
  - **Cell**, the value of the clicked cell.
  - **Table as Markdown**, the current view (respecting any filter and sort) as a Markdown table.
  - **Document (CSV source)**, the raw file text.
- **Paste** pastes clipboard text into the grid. A tab- and newline-separated block spreads across a range of cells starting at the clicked cell (or the top-left of a selected block); a single value pasted onto a multi-cell selection fills every selected cell. The paste is undoable. Ctrl+V does the same.
- **Insert** submenu:
  - **Row above**, **Row below**, **Column left**, **Column right**, each relative to the clicked cell.
  - **Add rows...** and **Add columns...** open a small prompt to add several at once.

  Right-click a header cell and **Row above**, **Row below**, and **Delete row** are left out, since no body row is selected there; Column left, Column right, Add rows..., Add columns..., Delete column, and the sort actions still appear.
- **Delete row** and **Delete column**, on the clicked cell's row and column. The grid keeps at least one row and one column.
- **Sort by this column** submenu: **Ascending**, **Descending**, **Clear sort**. Sorting is view-only, so the saved file keeps its original row order.
- Below the grid actions you still get **Print**, holding **Print / Save as PDF...** and **Black and white...** (both print the entire table, carrying the current filter and sort, with the headings repeated on each sheet), **View as hex** (when **Enable the binary inspector** is on), **Select all** (which here selects every grid cell, ready to copy, rather than the page text), **Zoom to**, and **Keyboard shortcuts…**.

The grid has more on board than the right-click menu shows. The bar above it has a live row filter, a delimiter override (auto, comma, semicolon, tab, pipe), and Header / Wrap / Freeze toggles. In the grid itself you can double-click a cell to edit it, drag column and row edges to resize, click a header to cycle its sort, and use the hover + / x controls in the gutter and above each column to add or remove rows and columns. To copy, use the Copy item on the right-click menu (the focused cell or the selected block). To insert a row, use the + control in the gutter or the right-click menu.

### Driving the menu from the keyboard

The menu works from the keyboard as well as the mouse. However you open it, the first item takes focus. Once you press a key the item under focus is ringed, the same ring the toolbar's drop-downs use; until then nothing is ringed, so a menu opened with the mouse shows only the row under the pointer. Moving the pointer onto a row takes the highlight back to the mouse and the ring goes, and focus moves to that row, so the next arrow key carries on from where the pointer is. From the keyboard:

- **Up** and **Down** move between items.
- **Home** and **End** jump to the first and last item.
- **Enter** or **Space** runs the item under focus. On a submenu parent, such as Copy or Zoom to, it opens the submenu instead and moves to its first entry.
- **Right** opens the submenu under focus; **Left** steps back out to its parent.
- **Escape** or **Tab** closes the menu.

Close it from the keyboard and focus returns to wherever it was before the menu opened, so you carry on from the same spot.

### Touch: press and hold

A touchscreen has no right-click, so press and hold opens the menu instead. Hold one spot for about half a second and the menu opens there, at the point you pressed. A quick tap or a drag does not open it: lifting your finger, or moving it more than a few pixels, cancels the hold, so scrolling and tapping carry on as normal.

### The HTML View menu

The rendered HTML View is its own framed page, so the main menu above does not reach inside it. It carries its own small menu instead. Right-click inside the HTML View and you get:

- **Copy**, only when you have text selected in the page. Copies the selection.
- **Select all**, always. Selects the whole rendered page, ready to copy.
- **Print...**, always. Prints the rendered page.

Click outside the menu, press Escape, or scroll to close it. Zoom stays with the HTML View's own frame controls, as noted above.

## The Save menu in the toolbar

The Save control at the top is a split button: the disk icon on the left is **Save**, and the small caret next to it opens the rest of the save and export actions.

<div align="center"><img src="images/save-menu.png" width="320" alt="The Save split button with its drop-down open: Save As, Save a Copy, Export as HTML and the Print submenu, closed"></div>

- **Save.** The main button. Writes the current file in place. It is greyed out until you have unsaved changes and a real file path to write to.
- **Save As...** Writes the document to a new file you choose. Available whenever there is something loaded or edited.
- **Save a Copy...** Writes a copy to a new file without changing which file you are editing. Same availability as Save As.
- **Export as HTML...** Markdown only. Writes the rendered document out as an HTML file. Hidden for other kinds.
- **Export as Plain text...** Code and text files only (everything that is not Markdown). Hidden for Markdown.
- **Print / Save as PDF...** Offered for any kind that has content loaded. Prints the document, in the palette you are reading it in, or saves it as a PDF through the print dialog.
- **Black and white...** Under the same Print entry. The same document on a plain sheet with none of the palette on it. Also offered for any kind with content.

So the export entry you see depends on the file: a Markdown document shows **Export as HTML**, a code or text file shows **Export as Plain text**, and the two print commands are there for both. The two export entries never show together.

A book or a PDF is read-only, so the Save button itself is hidden, a printer stands in for the caret, and the menu holds only the two print entries. Each asks first what to print; see [Printing a book](10-ebooks.md#printing) and [Printing a PDF](11-pdf.md#printing).

## The other drop-downs on the toolbars

Every drop-down on the two toolbars has the same look: the bar's own colour and rim, rounded rows, and a column on the left where a tick marks the choice in use. That covers the Save menu, **Recent files**, the page colour panel for a book or a PDF, the heading, case and alignment lists on the editing toolbar (hold the button), and the list of earlier versions you get by holding Undo or Redo; the list of sizes on the zoom pill is the same. Each one opens under its button, or above it when there is more room there, and scrolls if the pane is too short to show it whole. The arrow keys move through it, **Home** and **End** jump to either end, **Right** opens a sub-list such as Print and **Left** leaves it, and **Escape** closes it and puts the focus back on its button. As on the right-click menu, one row is marked at a time: the ring shows once you use the keys, and moving the pointer onto a row takes the mark back to the mouse. An arrow key pressed while the pointer rests on a row starts from that row.

**Recent files** lists the files you opened last, newest first, leaving out the one on screen. A book or a PDF shows its kind, its title where the file has one, its file name and where you left it (the book's percent, the PDF's page) while **Remember where you stopped** is on. With a book or a PDF open, books and PDFs come first under their own heading and the other files follow under theirs.
