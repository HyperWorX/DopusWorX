# E-books

Open an `.epub` file and DopusWorX shows it as a book in the viewer pane: a
title page, the contents, and the chapters set one after the other. Out of the
box that is a serif face on a paper-coloured page, turned a page at a time;
the **Books** tab in Settings chooses the type, the page and how the book
reads, and zoom works on top as it does for any file.

The book view is read-only, so the mode tabs along the top are not shown. EPUB
2 and EPUB 3 both work.

Zoom for a book is on the zoom pill at the bottom right of the pane: minus,
the zoom level and plus. A click on the level opens a list: **Fit width** and
**Fit page**, then the sizes, the one in use ticked, and **Reset zoom**.
**Fit width** makes the page, or the two-page opening, as wide as the pane;
the line keeps the length set in Settings and the type grows to suit. Where
the page already takes the pane, as in a narrow pane, it stays at 100%.
**Fit page** is the page as set in Settings, whole in the pane. A fit holds
when the pane changes size or a Books setting changes the page's width, and
the pill reads its name; any other zoom ends it, and the next book opens at
100% with no fit. The pill is in view while the book is zoomed or fitted, on
any change of zoom and when the pointer comes near that corner; at 100% it
stays out of sight until then. Ctrl+plus, Ctrl+minus and Ctrl+0 zoom as
well. While the book is not at 100%, or a fit is on, the toolbar has a
**Reset zoom** button, which takes it back, as Ctrl+0 does. The half-filled
circle on the toolbar opens a panel in the toolbar's own colours:
**Page colour**, the same six as the setting below as round swatches showing
each page with **Aa** in its ink (**Palette** is the colours of the rest of
the app), and **Theme**, a switch of three: **Auto**, which follows Opus,
**Light** and **Dark** (greyed while a named palette sets it). A pick there
is saved as the setting, and **More settings...** at the foot of the panel
opens the Books tab. The toolbar's **Recent files** button puts recent books
and PDFs first, with their titles and how far you read; see
[06-context-menus.md](06-context-menus.md).

In a narrow pane the toolbar gives up room in two steps. At 400 pixels or
less **Reset zoom** goes, so Print and Settings stay on the bar, and the
pill's list still has it; at 340 or less the page colour button goes too.
The right-click menu keeps all of them at any width.

## Opening a book

A book opens on its title page: the cover, the title, the author, then the
publisher, the year, the language and a reading time, the description, and a
**Start reading** button. The reading time assumes 230 words a minute and
appears once the whole book has loaded, so its presence on the title page is
the sign that loading has finished. A long description is cut to four lines,
with **More** and **Less** underneath to expand and collapse it. A book with
no cover picture gets a plain cover set from its title in the accent colour of
the current palette.

Under that sits the book's own contents list. Each row shows how far into the
book that chapter starts, as a percentage. Click a row to jump to it.

## Reading

A book opens one screen at a time, the way a real book does. Click the margin
to the right of the sheet, or press Right, Down, PageDown or Space, to turn
to the next page; Left, Up, PageUp or Shift+Space, or a click in the left
margin, goes back one. The mouse wheel turns a page a notch at a time. A
trackpad swipe or a swipe across a touch screen turns one page, however
long the swipe, so a coasting flick does not shoot several pages past. With
**Two pages** or **One page**, Home goes to the title page and End to the
last page. With **Two pages**, a pane wide enough for two lines of the
chosen length side by side shows a left and a right page; below that width
the view falls back to one page. When the shortcut
guide, a menu or a dialog is open over the book, keys and the wheel act on
it, not on the page behind.

The book's own stylesheets and fonts are left behind: the type, the page
colour and the line length are the ones on the Books tab. While **The book's
own styling** is kept, so is what the text itself marks: words set in italics
or bold, and alignment written into the text (an `align` attribute, or an
inline `text-align`), so a passage the author set centred or right-aligned
reads that way. Alignment that only came from the book's stylesheet goes with
the stylesheet, and colours, sizes and fonts written into the text are never
taken.

With indented paragraphs, the paragraph a chapter opens with, after its
heading, starts at the left edge, the way printed books open a chapter.
**Flush chapter opening** in Settings turns that off.

Right-click the book for its reading menu: **Copy**, **Find...**,
**Contents**, **Go to chapter** (the chapter you are in ticked), **Pages**,
**Page colour**, **Theme**, **Zoom to**, **Open in new window** (in the pane),
**Open with its program**, **Show in Opus**, **Recent books and PDFs**,
**Print**, **View as hex**, **Select all**, **More settings...** and
**Keyboard shortcuts...**; the whole menu is in
[06-context-menus.md](06-context-menus.md#books-and-pdfs). **Pages** offers
**Two pages**, **One page** and **One long page**. It is the same choice as
**Pages** in Settings, so the dialog follows it and the next book opens the
same way.

Text in a book can be selected: drag across it, double-click a word,
triple-click a paragraph, or click and Shift+click. Ctrl+A and **Select all**
take the book's text only, not the toolbar or the pills. The highlight is
worked out from the book's own page colour, so it shows on every one. A click
on **Copy** copies the selection, or the text on the page when nothing is
selected. Hover it for more: with text selected, **Selection** and
**Selection with its source**, which puts the book's title, author and
chapter under the quote; with nothing selected, **Text on this page** and
**Title and author**.

Pictures inside the book are shown in place. A book cannot load anything from
the internet and cannot run scripts, so what reaches the page is what is
inside the file.

Links between chapters jump within the book. Web links open in your browser.
Mail links and anything else are shown as plain text.

### How a page turns

A turn runs in one of four styles, set in Settings. **Curl** peels the page
from its outer bottom corner along a fold that starts on a slant and stands
upright as it reaches the spine, the way a sheet of paper lifts when you
turn it by the corner; the peeled part lies folded back over the page, with
a lit rounded edge. In a two-page spread the back of the sheet carries the
next left-hand page and comes down on the left, as a bound book does; in
a short enough chapter its print runs round the bend as well, so the fold
is not a blank edge, and in a very long chapter the bend is plain paper
with light on it. On a single page the back is the paper itself with the
page showing faintly through, the bend is plain paper, and the sheet
leaves over the left edge. Going back runs the same
turn in reverse. **Slide** sends the next page in from the side. **Fade**
takes the current page out and brings the next one in. **None** swaps the
pages with no animation.

A jump that is not an ordinary turn (the contents, a link, **Start
reading**, **Continue reading**, **From the beginning**, the chapter
arrows on the pill, the **Title page** row in the contents, **Go to note**,
Home and End) uses a short fade instead, so a long jump never looks like a
page turn gone wrong. With the effect set to **None** a jump has no
animation either. If the system is set to reduce motion the view switches
off the animation of its own accord. A chapter big enough to be slow to
copy for a Curl turn drops back to Slide for that page, so the turn stays
smooth.

### Scrolling as an alternative

For readers who prefer a long page, **Pages** offers **One long page**.
There the chapters run on as a single scroll, in the same type and page
colour and at the same line length. Page turns and the two-page view belong
to **Two pages** and **One page**; **One long page** has neither.

## Footnotes and endnotes

Click a note mark and the note opens in a small popover: above the mark where
there is room, below it otherwise. When the note also has a place on the page,
a **Go to note** button appears at the foot of the popover so you can read it
in context. A note that has its own place on the page and runs past about
1,600 characters is not opened in the popover at all; the click goes straight
to it, since a long note reads better in the flow. Footnotes the book marks as
kept out of the running text are hidden on the page and only open in the
popover, so they are still reachable; endnotes stay where they are and read
both ways.

## Progress and the chapter pill

A hairline progress indicator runs along the top of the pane. Once you are
past the title page, a chapter pill appears along the bottom while you turn
pages or move the pointer, and hides again when the page is still. It shows
previous and next arrows on either side of the current chapter's name and
the percentage read, or the time left in the chapter or the book when
**Reading progress** is set to one of those. The arrows step a chapter at a time, so the next arrow
goes to the start of the next chapter rather than one page further on.

Click the name on the pill to open the contents, with the chapter you are in
marked, the reading time left shown at the top, and a **Title page** row at
the head of the list for jumping back to the cover.

## Where you were up to

Your place is remembered per book, for the last 200 books you have read. A
place already on record is not replaced by a short look at the start of the
book. It changes when you jump somewhere (the contents, a link, **Start
reading**, **Continue reading**, **From the beginning**, Previous or Next),
when you read past it, when you read on for a few screens, or when you stay
in the book for about a minute. Open a book you have read before and the
title page offers **Continue reading** (with the percentage you had reached)
alongside **From the beginning**. The place is kept through a resize, a
change of page width or zoom, a change to any of the Books settings, and a
switch between the three **Pages** layouts: the words you were reading stay
on the screen at any size or layout.

Back and Forward, a reload of the same book and a return from **View as hex**
bring you back to where you were, not to the title page, whether **Remember
where you stopped** is on or off. In the viewer pane the pop-out button in
the top right corner opens the book in a window of its own at the same place.

## Find

**Ctrl+F**, the find button on the toolbar or **Find...** on the right-click
menu searches the whole book once it has finished loading, not just the
chapter on screen. The reading time on the title page is the sign the load
has finished; wait for it to appear before searching if you want every
match. Find searches the book's own words only: the buttons and the line of
facts on the title page, the percentages in the contents and the view's other
labels are passed over, and so are the hidden copies the view makes to
measure a line and to turn a page, so each match is in the text you are
reading.

## Printing

**Print / Save as PDF** prints the chapters and their pictures without the
title page. Footnotes the book keeps out of the running text are printed in
place. Print the book once it has finished loading, so no chapter is left
off.

Before the print dialog a **Print** box asks what to print. **Chapters** is
**Whole book**, **Current chapter** (once you are past the title page), or
**Chosen chapters**, which lists the chapters to tick. **Colour** is **As
shown on screen**, in the page colour you read in, or **Black and white**.
The choices are kept for the next print, and **Black and white...** opens the
box with **Black and white** chosen for that print only. The print dialog
that follows has the printer, copies, paper and orientation. A book with
nothing to print, a locked one for example, says so instead, and **Print** is
greyed on its right-click menu.

Pictures are loaded as you come near them, and the rest carry on loading in
the background until about 32 MiB of them has been read. A book holds at
most about 128 MiB of pictures at once: past that, the ones furthest from the
page you are on are let go, their space on the page kept, and they come back
as you return to them. A file that only claims to be a picture is not shown.
Printing reads every picture in the chapters being printed, so none has to
be looked at first.

## Copy-protected books

DopusWorX does not remove or get round copy protection. What it can show
depends on which files inside the book are encrypted.

Leaving copy protection alone is deliberate. DopusWorX runs inside Directory
Opus, and staying out of it keeps both of them on the right side of
publishers and the law. A protected book can still be read in the app it was
bought for, and **Open with its program** on the notice below hands it to
the program Windows has for EPUB files. Other software exists for protected
files; HyperWorX does not provide, recommend, endorse or support any of it.

- **Only pictures, sound, video, fonts or stylesheets encrypted.** The book
  opens and reads as normal. Each encrypted picture is left out, the same as
  a missing one, with no broken image in its place. If the cover is
  one of them, the title page makes a cover from the title. A book that only
  scrambles its embedded fonts opens the same way; those fonts are not used
  anyway.
- **A chapter, the contents or anything else encrypted.** The book stays
  locked. In its place is a notice with the title, the author and the cover
  where the book has them unencrypted, the line **This book is
  copy-protected, so it cannot be shown here.**, and the protection's name
  when the book says which it is: Adobe DRM, Readium LCP or Apple FairPlay.
  Two buttons under it work as they do on a PDF that will not open: **Open
  with its program** opens the book with the program Windows has for EPUB
  files, and **Show in Opus** shows it selected in its folder.

## Books settings

Books have a tab of their own in Settings, **Books**, with three cards: **Text
and page**, **Reading** and **PDFs**. A change reaches the open book when you press
**Apply**, and the book keeps you on the words you were reading. A change to
a setting that has nothing to do with books leaves the book as it is.

### Text and page

At the top of the card is a sample page, set by the same rules as a book, so
it shows the rows below working together: the face, size and spacing, the
paragraphs, the page colour, the line length and the margins, drawn to scale
in the Body font size you have. **English** and **中文** switch its text.

Under it, **Start with a look** fills every row of the card in one go. A look
lights up while the rows match it; change a row and it reads **Your own mix**.
Nothing is saved until **Apply**.

| Look | What it sets |
| --- | --- |
| **Book** | The defaults: Sitka Text at 118%, Comfortable spacing, indented and justified paragraphs with a flush chapter opening, a Paper page, a medium line. |
| **Classic** | Palatino at 108% on Sepia, with Book spacing. |
| **Large print** | Georgia at 130%, Relaxed spacing, a gap between paragraphs, ragged lines with no hyphens, a short line and wide margins, in the palette's colours. |
| **Night** | Georgia at 105% on the Night page, with Book spacing. |
| **Plain** | The document's own type: the Body font at its own size and line height, a gap between paragraphs, ragged lines, the book's own styling ignored, the palette's colours and a line that follows the page width. |

| Setting | What it does |
| --- | --- |
| **Typeface** | The face books are set in. Left empty it is Sitka Text. **Same as the Body font**, at the top of the list, sets books in your Body font. Faces suited to long reading come next, then every font on the machine. The book's own fonts are never loaded. |
| **Text size** | Book text as a share of the Body font size, from 70% to 200%, tables and captions included. 118% by default. Zoom still works on top. |
| **Line spacing** | **Same as documents** uses the Body line height. **Tight**, **Book**, **Comfortable** (the default), **Relaxed** and **Double** run from 1.3 to 2. Quotes take the same spacing; with **Same as documents** they keep the documents' quote spacing. |
| **Paragraph style** | **Indented, like a printed book** (the default): each paragraph after the first starts with an indent, with no gap between them. **A gap between**: no indent, and the documents' paragraph spacing. |
| **Justify paragraphs** | On by default, so lines run edge to edge. Off leaves them ragged. |
| **Hyphenate long words** | On by default. Long words break at line ends, in the book's own language, justified or not. |
| **Flush chapter opening** | On by default. With indented paragraphs, the paragraph a chapter opens with starts at the left edge. Off, it is indented like the rest. With a gap between paragraphs nothing is indented, so it makes no difference. |
| **The book's own styling** | **Keep its italics, bold and alignment** (the default) keeps the words the book sets in italics or bold and the lines it centres or sets to the right. **Ignore it** sets every word in your type and every line to the left. Colours, sizes, fonts and the book's stylesheets are never taken either way. |
| **Page colour** | **Palette** uses the colours of the rest of the app. **Paper** (the default), **Sepia**, **Grey**, **Night** and **Black** each bring a page and an ink chosen together, at least 7:1, and all the text in a chapter takes that ink, tables, quotes, code, list numbers, bold type and note marks included, and so do the title page and the contents. The card round the book takes the page colour too, in every layout. The arrow keys move between the colours. Selected text is highlighted in a colour worked out for each page; **Selection highlight colour** on the Appearance tab sets one of your own. |
| **Line length** | Characters to a line of ordinary text in the chosen face and size: **Short** about 55, **Medium** about 66 (the default), **Long** about 80. **Follow the page width** lets the line run to the Page width setting. A line in Chinese holds about half as many characters. On **One long page** a line longer than the Page width makes the page wider to hold it. Where the pane is too narrow the line is as long as it allows, and **Two pages** needs room for two lines side by side. |
| **Margins** | Room either side of the text inside the page: **Narrow**, **Normal** (the default) or **Wide**. The binding between two pages is separate. |

### Reading

| Setting | What it does |
| --- | --- |
| **Pages** | **Two pages** (the default): an open book, turned a page at a time, when two lines of the chosen length fit side by side, otherwise one page. **One page**: a single sheet whatever the width of the pane. **One long page**: the whole book as one scroll. The same choice as the **Pages** submenu on the book's right-click menu. |
| **Page turn effect** | How the next page arrives with **Two pages** or **One page**: **Curl** (the default) peels the page from its bottom corner and folds it over, **Slide** sends the next page in from the side, **Fade** takes the current page out and brings the next one in, **None** swaps them with no animation. **One long page** just scrolls, so this has no effect there. |
| **Footnotes** | How a note mark opens. **Popup beside the mark** (the default) opens a short note beside the mark so you can keep reading the page; **Jump to the note** goes straight to the note where it sits in the chapter. Footnotes the book keeps out of the running text still open in the popup even when Jump is picked, since there is nowhere on the page to jump to. |
| **Remember where you stopped** | On by default. Keeps a bookmark per book at the page you last had open and offers **Continue reading** on return. A book still opens on its title page either way. Off stops new places being recorded and the title page offers only **Start reading**; places already saved are kept and come back if the setting is turned on again. It covers PDFs too: on, a PDF opens again at the page, the place on it and the zoom you left it at; off, it opens at its first page, fitted to the width. |
| **Reading progress** | What the chapter pill shows: **Percentage** (the default), **Time left in chapter** or **Time left in book**, worked out at 230 words a minute. **Off** hides the progress line across the top and the figures on the pill, on each contents row and on **Continue reading**. The pill with the chapter name and its arrows stays, and so do the reading time and the time left in the contents. |

### PDFs

The last card has one row for PDFs, **Page colour**, as tiles like the books'
one: **As printed** (a printer on the tile), **Palette** (the default),
**Same as books**, whose tile shows and follows the **Page colour** on the
**Text and page** card, and the book colours **Paper**, **Sepia**, **Grey**,
**Night** and **Black**. Pictures in a PDF keep their own colours, and a PDF
prints as printed unless another colour is chosen when it is printed.
Whether the pane shows PDFs is set on the **File types** tab, not here; see
[11-pdf.md](11-pdf.md).

## File types setting

Settings has an **E-book** row on the **File types** tab (`.epub`). By
default **Pane** is on and the DOpus and Explorer columns are off, so a book
previews in the viewer pane while double-click still opens whatever reader
you already use. The row has no Highlight Grammar picker, since the book
view reads EPUBs and nothing else; no other extension can be mapped to it.

On an install upgraded from a version that did not yet support EPUB, books
usually preview in the pane straight away: the plugin adds `.epub` to the
types the pane handles the first time it enumerates. The row also arrives
ticked on **Pane** the first time Settings is opened; a tick cleared by
hand is kept only when you press **Apply file associations**, not the
dialog's own **Apply**. A choice saved that way is never re-offered. On an
install old enough that its saved settings predate the record of which
types the panel has already offered, nothing is added automatically: the
row arrives unticked, and the type takes effect only once you tick **Pane**
and press **Apply file associations**. To have a double-click inside
Directory Opus or in Windows Explorer open the book in DopusWorX, tick
**DOpus** or **Explorer** on the row and press **Apply file associations**
as well; that button restarts Directory Opus itself, and asks for
administrator rights when an **Explorer** box is ticked or has just been
unticked, so finish any other changes in the dialog first.

## Limits

- EPUB only. MOBI, AZW, FB2 and comic archives (CBZ / CBR) are not
  supported.
- Fixed-layout books are shown as flowing text; the fixed page design is not
  preserved.
- Drawings written inline as SVG are not shown. A separate SVG file used as
  an ordinary picture is shown, and a cover page that is an SVG wrapped
  round a picture keeps the picture.
- Maths written as MathML, and audio and video inside a book, are not shown.
- The book's own stylesheets, embedded fonts and publisher typography are
  not used; the Books settings set the type and the page instead.
- Right-to-left books (Arabic, Hebrew and the like) read in the correct
  direction within each line, but pages still turn from left to
  right. One long page scrolls down regardless.
- A single chapter file over 12 MiB, or what is left of a book once its
  text passes about 100 million characters, is not shown; **This part of
  the book could not be shown.** stands in its place. A book with more
  than 4,000 parts is cut at 4,000. A picture over 32 MiB is left out.
- A very large single chapter can make the pane pause for some seconds
  while it fills.
- A chapter heavy enough that copying its markup for the turn would be
  slow slides across instead of curling over. The
  measure is the unpacked size of the chapters that have a piece on the
  screen being copied, with a cut-off around 420 KiB.
- When the system is set to reduce motion, page turns switch off: pages
  are swapped with no animation whichever style Settings holds.
- Footnotes the book keeps out of the running text always open in the
  popup, even when **Footnotes** is set to **Jump to the note**, since
  there is nowhere on the page to jump to.
- The usual size limit applies: a book over 100 MB is not shown.
- A book that stops the viewer twice running is not opened again; a notice
  says so, with **Open with its program** and **Show in Opus**.
- A damaged file, or one that is not an EPUB inside, shows **This file could
  not be opened as a book.** in its place, and a book that fails to read any
  other way shows **This book could not be read.** Both have **Open with its
  program** and **Show in Opus** under them, as does the notice when the file
  itself cannot be had (missing, locked by another program, or a cloud file
  not on this PC yet).
