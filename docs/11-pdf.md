# PDFs

DopusWorX can show a PDF in the viewer pane: its pages one under the other,
each on a card of its own, with a page pill along the bottom, find, copying,
links that work and printing. PDFs start off, so the first step is to turn
them on. A link to a PDF from a note opens here whether they are on or not.

The PDF view is read-only, so the mode tabs along the top are not shown and
the toolbar drops everything that edits or saves text: undo, redo, wrap, the
word count and the encoding readout. The Save menu keeps only its Print
entries, and shows a printer in place of its caret. In front of find the
toolbar has the zoom and a page colour button, described under
[Zoom and fit](#zoom-and-fit) and [Page colour](#page-colour).

## Turning PDFs on

Settings has a **PDF** row on the **File types** tab (`.pdf`), with a `pdf`
marker where the Highlight Grammar picker would be. The row starts with
**Pane** and **DOpus** off, on a fresh install and on an upgrade alike, since
turning it on takes over the PDF preview Opus already gives you.

Tick **Pane** and press **Apply file associations**, and from the next time
Opus starts the viewer pane shows PDFs in DopusWorX in place of Opus's own PDF
preview. That preview comes from Opus's Documents plugin, which Opus asks
before DopusWorX, so Apply tells it to leave PDFs alone; untick **Pane** and
Apply again and PDFs go back to it. Nothing else in that plugin changes, and a
copy of its settings from before the first change is kept in the DopusWorX
settings folder. If the pane still shows another preview after the restart,
the order of viewer plugins in Opus decides which one the pane uses. **DOpus**
stays off unless you tick it as well, so a double-click still opens the PDF
reader you already use. A PDF over 100 MB stays with Opus whatever the row
says.

Ticking **Explorer** asks Windows to open PDFs in DopusWorX too. Windows
protects its choice of PDF app and may keep its own. When it does, Settings
says so the next time you open it after Opus has restarted, and shows an
**Open Windows Default apps** button beside the other file-type buttons, which
takes you to the Windows page where you can pick DopusWorX by hand.

The page colour PDFs are shown in is on the **Books** tab; see
[Page colour](#page-colour) below.

## Opening a PDF

A PDF you have not opened before starts at page 1, fitted to the width of the
pane. While **Remember where you stopped** is on (Books tab, on by default), a
PDF you come back to opens at the page you left it on, at the same place on
that page, and at the zoom or fit you had; the last 200 PDFs are remembered.
Back and Forward, and a reload of the same file, always return to the place
you were, whether the setting is on or off. With it off, every fresh open
starts at page 1 fitted to the width.

In the viewer pane, the pop-out button in the top right corner opens the PDF
in a viewer window of its own at the place you are reading. While
**Remember where you stopped** is on, the new window has the same page, the
same place on it and the same zoom or fit; while it is off, the same page.
A book or a note popped out the same way opens where you were in it too.

Only the pages on screen and just beyond are drawn, so a long PDF opens about
as fast as a short one.

## Moving around

A pill along the bottom of the pane shows **Page 3 of 40** between a previous
and a next arrow. It appears while you scroll, or when you move the pointer
near the bottom of the pane, and hides again when the page is still. Click the
page number, type another one and press Enter to go there; Escape leaves it
as it was. **Go to page...** on the right-click menu, or **Ctrl+G**, opens the
same page number for typing. When the PDF has its own contents (an outline), the pill has a
contents button that opens them in a drawer, with the part you are in
marked; click an entry to go to it. The last
button on the pill switches between **Fit page** and **Fit width**. A hairline
along the top of the pane shows how far down the file you are.

The keys, the same as the **Page up / down, first / last page** row in the
shortcut guide:

- **Page Down** and **Page Up** go to the next and previous page while a whole
  page fits on the screen. When a page is taller than the pane they scroll, as
  they do anywhere else.
- **Right** and **Left** go to the next and previous page, unless the pages are
  wider than the pane, when they scroll sideways. **Up** and **Down** scroll.
- **Home** and **End** go to the first and last page.

## Zoom and fit

Zoom works from 50% to 300%. The toolbar has its own zoom for a PDF: minus
and plus step through the sizes, and the figure between them shows the zoom,
or **Fit width** or **Fit page** while the PDF is fitted to the pane, and
opens a list with **Fit width** and **Fit page**, the sizes from 50% to 200%,
and **Reset zoom**. Minus greys out at 50% and plus at 300%. Ctrl and the
mouse wheel, Ctrl+plus and Ctrl+minus (on the number pad too), Ctrl+0 to go
back to 100%, a trackpad pinch, the zoom pill at the foot of the pane and
**Zoom to** on the right-click menu work as they do for any file, and **Zoom
to** also has **Fit width** and **Fit page** at the top. A pinch on a touch
screen zooms the pages too. The pages are drawn again at the new size, so type
stays sharp rather than being stretched.

In a pane narrower than about 520 pixels the toolbar leaves out minus and
plus and keeps the figure and the page colour button.

## Page colour

**Page colour**, in the **PDFs** section of the **Books** tab, sets the page
and the ink a PDF is shown in:

| Choice | What it does |
| --- | --- |
| **As printed** | The colours in the file, usually black on white. |
| **Match the theme** | The default. The page and text colours of the rest of the app, light or dark. On a dark theme the page turns dark and the type light. |
| **Same as books** | The **Page colour** chosen for books on the same tab. |
| **Paper** | A warm off-white page with dark ink. |
| **Sepia** | A deeper cream page with brown ink. |
| **Grey** | A mid-grey page with light ink. |
| **Night** | A near-black page with soft light ink. |
| **Black** | A black page with grey ink. |

Pictures keep their own colours in every case, so a photograph or a scanned
page is never shown as a negative. A PDF prints as printed unless you choose
otherwise when you print (see [Printing](#printing)).

The half-filled circle beside the zoom on the toolbar opens a panel of the
same colours as round swatches, each showing the page with **Aa** in its ink,
the one in use ringed, so the page can change colour while you read, at the
place you are; a pick is saved as this setting. Under them, **Theme** is a
switch of three, **Opus**, **Light** and **Dark**, that sets the whole app to
follow Opus or to light or dark, the same as the Default Auto, Default Light
and Default Dark palettes in Settings. A named palette sets light or dark
itself, so while one is in use the switch is greyed. The arrow keys move
through the panel, Enter picks, and Escape or a click elsewhere closes it. The
right-click menu has both lists, as **Page colour** and **Theme**.

## Copying text

Select text on a page and copy it as usual. The copy is the words, not the
glyphs: ligatures such as "fi" come apart into their letters, and stray null
characters some files carry are dropped. **Copy**, **Entire document** on the
right-click menu copies the text of every page. Ctrl+A selects only the pages
drawn so far, so the right-click menu has no **Select all** for a PDF; use
**Entire document** to take the whole file.

## Find

**Ctrl+F**, the find button on the toolbar or **Find...** on the right-click
menu opens the find bar and searches every page, including the ones not
drawn yet. Match case, whole word and regular expression all work; there is no
replace. The count reads like 3 / 10, and the bar says what it is doing:

| Shown | Meaning |
| --- | --- |
| searching | Still going through the pages. |
| no matches | Nothing in the file matches. |
| no text to search | The PDF has no text, only pictures of pages, as a scan does. There is no text recognition. |
| bad regex | The regular expression cannot be read. |
| too long to search for | More than 1000 characters were typed. |
| pattern too slow, stopped | A regular expression took longer than a second and a half on one page. |
| search failed | Something went wrong during the search. |

A search stops counting at 50,000 matches.

## Links inside a PDF

A link in a PDF only does something when you click it or press Enter on it.
Nothing in the file can follow a link on its own.

- A web or mail address opens in your browser or mail program.
- A link to a place in the same PDF jumps there.
- A link to a file follows the same rule as any link in DopusWorX: it opens
  here if DopusWorX can show it, otherwise an ordinary document opens with its
  own program, otherwise the file is shown selected in its folder in Opus. A
  link to another PDF that names a page or a named place opens that PDF there.
  A file link is followed when it is a drive path, a `file:` address or a path
  relative to the PDF; one to a network share, or one that goes up a folder
  with `..`, does nothing.
- **Ctrl+click** on a link to a file opens it in a new DopusWorX viewer window,
  at the page the link names. A PDF opens that way even while the PDF row is
  off. A Ctrl+click on a link to a place in the same file opens the file in a
  new window at that page. A web or mail link opens in your browser or mail
  program either way.

Right-click a link to a file for the same menu links have in a note: **Open in
DopusWorX**, **Open in new window**, **Open with its program**, **Show in
Opus**, **Show in a new Opus tab** and **Copy path**. A link in a PDF has no
text of its own, so there is no **Copy link text**. A web
or mail link gets **Copy link address** and **Open link in browser**. See
[06-context-menus.md](06-context-menus.md).

A PDF's own scripts never run. Form fields and comments are not live: whatever
was filled in or marked up shows as part of the page, but nothing can be typed
into, and links are the only part of a page that responds to a click.

## Linking to a PDF from a note

A Markdown link to a PDF can name a place in it:

- `[report](report.pdf#page=3)` opens the PDF at page 3.
- `[report](report.pdf#nameddest=Summary)`, or the shorter
  `[report](report.pdf#Summary)`, opens it at the place the file calls
  Summary.

Ctrl+click carries the place to the new window. A wikilink works the same way:
`[[report.pdf#page=3]]` opens the PDF at page 3.

## Embedding a PDF in a note

`![[report.pdf]]` in a note shows a card for the PDF rather than its pages:
the file name, **PDF**, and the page count when it can be read without opening
the file: for a PDF you have opened before, or one that lists its pages
plainly within its first 8 MB. `![[report.pdf#page=12]]` adds **opens at page
12**. Click the card, or press Enter on it, to open the PDF here at that page;
Ctrl+click opens it in a new window.

## Printing

Print a PDF with **Ctrl+P**, **Print** in the Save menu, or **Print** on the
right-click menu. First a **Print** box asks what to print:

| Row | Choices |
| --- | --- |
| **Pages** | **All**, **Current page**, or **Range**, typed as pages and runs such as `1-5, 8`. |
| **Colour** | **As shown on screen** (in the page colour you read in), **As printed** (the colours of the file), or **Black and white**. |
| **Size** | **Fit to the sheet**, each page fitted whole with no margin added, or **Actual size**, the page at its own measure. |
| **Quality** | **Standard** draws the pages at 150 dpi, **High** at 300 dpi, sharper and slower. |

The choices are kept for the next print. **Black and white...** opens the same
box with **Black and white** chosen, for that print only. **Print** goes on to
the print dialog, which has the printer, copies, paper and orientation. A
**Printing** card shows **Getting page 1 of 40 ready to print** with a meter
while the pages are prepared; **Cancel** or Escape stops it.

The pages go to the printer as pictures, so **Save as PDF** in the print
dialog makes a PDF of pictures, not of text.

Up to 200 pages print at once. Asking for more says so in the box and offers
the range `1-200` in their place. A page that cannot be drawn prints as a
sheet saying so. A print started from outside DopusWorX's own print commands
gets a sheet saying where to print a PDF from.

## Protected PDFs

A PDF with a password asks for it before it opens. A wrong one gets **That
password did not open it. Try again.** Cancel, or Escape, leaves the file
unopened with a card saying so and three buttons: **Type the password**, **Open
with its program** and **Show in Opus**.

## When a PDF does not open

Each of these shows as a card with **Open with its program** and **Show in
Opus** under it:

| Card | Why |
| --- | --- |
| **This file could not be read.** | The file is missing, another program has it locked, or its path is not one DopusWorX may open. |
| **This file is damaged, or it is not a PDF.** | The file is not a PDF DopusWorX can read. |
| **This PDF is too large to show here.** | The file is over 100 MB. |
| **This file is not on this PC yet.** | A cloud file that has not been downloaded. DopusWorX does not download it to show it. |
| **This file is empty.** | The file has no bytes in it. |
| **This PDF is taking too long to open, so it has been left alone.** | It did not open within 30 seconds. |
| **This PDF could not be opened.** | Any other failure to open it. |

A single page that will not draw shows **This page could not be drawn.** in
its place. It is tried again when it comes back on screen or the zoom
changes, up to three tries in all.

If the viewer itself stops while showing a PDF, for example by running out of
memory on a huge file, it is started again and says **The viewer stopped while
showing this file and was started again.** If it stops again on the same file
within two minutes, the PDF is not opened a third time and the too-large card
shows instead.

## When the file changes

If another program changes an open PDF, it reloads at the same place and a
note says **Reloaded - file changed on disk**. There is nothing unsaved in a
PDF view, so there is no offer to save a copy first.

## View as hex

While **Enable the binary inspector** is on (it is by default), **View as
hex** on the right-click menu shows the file's bytes in the hex inspector.
The bar there offers **View as PDF** to go back; it has no box to always open
the file as text, since a PDF always opens in its own view. See
[09-binary-inspector.md](09-binary-inspector.md).

## Limits

- The view reads PDFs; it does not change them. Nothing can be filled in,
  signed, annotated or saved.
- There is no text recognition, so a scanned PDF with no text layer cannot be
  searched or copied from.
- The usual size limit applies: a PDF over 100 MB is not shown.
- Only the first 20,000 pages of a very long PDF are shown, with a note saying
  so.
- Printing from here takes up to 200 pages at a time, and the sheets are
  pictures of the pages.
