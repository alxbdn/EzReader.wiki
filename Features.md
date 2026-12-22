# Features and how they work

This page lists what EzReader does and explains, for each feature, what happens under the hood. For the module names used below, see [Architecture](Architecture).

**Contents:** [Home screen and modes](#home-screen-and-modes) · [Reading](#reading) · [Books and comics](#books-and-comics) · [Annotating](#annotating) · [Editing](#editing) · [Managing pages](#managing-pages) · [Export, convert and OCR](#export-convert-and-ocr) · [Compress and protect](#compress-and-protect) · [Printing](#printing) · [Settings and system integration](#settings-and-system-integration) · [Updates](#updates)

---

## Home screen and modes

EzReader opens on a home screen with five entry points: **Annotate & sign**, **Arrange pages**, **Protect & redact**, **Convert & compress** and **Quick look**. It also shows whether your version is up to date.

Once a file is open, the toolbar offers three modes: **Read**, **Annotate** and **Edit**. The side panel (open files and page thumbnails) and the File, Edit, View and Tools menus are the same in all three. A right click always offers what fits where you click: a file, a thumbnail, a page or the zoom level.

**How it works.** Each open file is a *document session* in the interface (`document-session.ts`) that tracks its path and unsaved changes. Annotations and page edits are kept in their own sessions with undo and redo. Nothing is written to disk until you save.

---

## Reading

| Feature | What you get |
|---------|--------------|
| Rendering | Sharp pages at any zoom |
| Zoom | Arrows beside the zoom level, Ctrl+wheel around the mouse, a typed percentage, fit to width or height, actual size (1:1, calibrated to your screen) |
| Page brightness | Dim glaring white pages, 1 % at a time down to 40 % |
| Layout | One, two or three pages per row, vertical or horizontal scrolling, full screen (F11) |
| Tools | Hand tool to drag the page, or text selection to copy |
| Search | Whole-document search (Ctrl+F) with jumps between matches, scanned pages included |
| Bookmarks | Ctrl+B marks a page; the side panel lists the marks |
| Side by side | Two open PDFs next to each other, with synchronized scrolling |
| Compare | The differences between two PDFs, in the text and on the page |
| Signature check | A banner says who signed the PDF and whether it changed afterwards |
| Forms | Fill in text fields, checkboxes and radio buttons |
| Document info | Page size, PDF version, author, producer, dates, keywords, fonts |
| Several files | Open many PDFs at once, listed in the side panel; rename with F2 |

**How it works.**

- **Rendering** uses [PDF.js](https://mozilla.github.io/pdf.js/) inside the webview (`pdf-viewer.ts`). Only the pages near the screen are drawn, which keeps very large files responsive. Document scripts are always off (`pdf-options.ts`).
- **Opening** goes through the Rust back end first: the path is added to the allowlist (`grants.rs`), and the file is read once to recover any EzReader annotations so they come back editable (`open_for_display`). PDF.js then loads the file through Tauri's local asset protocol.
- **Brightness** is a display filter on the page canvases. Only the screen changes, never the file, and the level is remembered between sessions.
- **Search** (`pdf-search.ts`, `doc-search.ts`) runs on the text PDF.js extracts from each page. Pages without text are read with OCR first.
- **Bookmarks** (`bookmarks.ts`) are kept in the app's local storage, not in the PDF. They follow their page when you reorder pages.
- **Compare** (`pdf-diff.ts`, `diff-modal.ts`) compares the words of each page and the rendered pages, as an overlay, side by side or as a list of text changes.
- **Signature check** (`pdf/pades.rs`) recomputes the digest of the signed bytes, on your computer. It tells whether the document changed. It does not ask an online authority whether the certificate is trusted or revoked.
- **Forms** are drawn by PDF.js's form layer. On save, the values are written into the PDF's AcroForm fields by `pdf/forms.rs`.
- **Document info** comes from PDF.js metadata; the font list is read by the back end (`pdf/fonts.rs`), which turns names like `ABCDEF+Calibri-Bold` into "Calibri Bold".

---

## Books and comics

EzReader reads DRM-free **EPUB** books, **CBZ** comics and **TXT** files, with a table of contents, bookmarks, adjustable text size and the light or dark theme. Your place in each book is remembered. On Windows and Linux, a book can be saved as a PDF.

**Web pages** (`.html`) open in their own layout instead, with zoom, search and save as PDF. Their scripts do not run and nothing loads from the internet. Your browser stays the default program for them.

**How it works.**

- EPUB and CBZ files are ZIP archives. EzReader opens them with its own small read-only ZIP reader (`epub-zip.ts`), which caps the size of each unpacked entry so a hostile file cannot fill the memory.
- An EPUB is read chapter by chapter from its package and table of contents (`epub-book.ts`, `epub-reader.ts`), then laid out as one flow and cut into A4 pages (`epub-pages.ts`), so page numbers do not depend on the zoom or the window. A CBZ shows its pictures one per page, in name order (`book-cbz.ts`); a click turns the page.
- A web page is shown in its own frame, without its scripts, by `web-page-reader.ts`.
- **Save as PDF** hands each chapter to the back end as a standalone HTML page with its pictures inlined and nothing active. An off-screen window, with no access to the app's commands, prints each chapter to PDF with the system webview (WebView2 on Windows, WebKitGTK on Linux). The back end then joins the chapters on A5 pages and adds the table of contents as bookmarks (`commands/book_pdf.rs`).

---

## Annotating

| Tool | Options |
|------|---------|
| Text | Font, size, color, background |
| Pencil | Freeform or straight lines, color, thickness, opacity, stylus pressure, eraser |
| Shapes | Rectangle, ellipse, arrow; outline and fill colors |
| Highlighter | Highlight, underline or strike out selected text; select it again to remove |
| Sticky notes | A note icon with text |
| Signatures | Draw one or import a picture; up to three saved |

Each change is validated with Enter or discarded with Esc, annotations can be dragged to another page, and everything can be undone and redone (Ctrl+Z, Ctrl+Y). Annotations stay editable when you reopen the file.

**How it works.**

- While you work, annotations live in the interface (`annotation-session.ts`) and are drawn on a canvas above each page (`canvas-overlay.ts`).
- **On save**, the back end (`commands/pdf.rs`, `pdf/writer.rs`) writes the annotations in an **incremental update** of the PDF, so the original bytes stay untouched:
  1. highlights, shapes, drawings, notes and text become **standard PDF annotations** (`pdf/iso_annots.rs`), which other programs such as Adobe Acrobat can edit;
  2. signatures, pictures, stamps and replacement text are drawn into one extra content stream per page, the *annotation layer*, with a record that keeps them editable in EzReader (`pdf/annotation_layer.rs`).
- **When the file is reopened**, EzReader gives you both kinds back as editable objects, along with many annotations made by other programs.
- **Text** annotations use the fonts installed on the computer, embedded in the PDF as subsets so the file looks the same elsewhere (`pdf/sysfont.rs`, `subsetter`).
- **Drawn signatures** are kept as vector curves, sharp at any size. Saved signatures are stored locally in the app's webview storage, never online.

---

## Editing

| Feature | What it does |
|---------|--------------|
| Edit text | Click existing text to replace it |
| Images | Browse for a picture or drop one on a page |
| Redact | Black out selected text or an area, permanently; find and mark a word, or auto-detect emails, phone numbers, IBANs, card numbers and ID numbers |
| Stamps | Hand-drawn check marks and crosses, in any color, or your own from a PNG, JPEG or SVG picture |
| Crop | Handles and automatic content margins |
| Straighten | Fix skewed scans by placing each corner with a magnifying loupe |
| Clean scan | Make scanned pages straight, white and sharp, in color, grayscale or black and white |
| Flip | Mirror pages vertically or horizontally |

**How it works.**

- **Edit text.** EzReader matches the PDF's font to an installed system font when it knows its name, or to the nearest built-in family, and picks up bold and italic from the font's flags or name (`font-match.ts`). It samples the background color behind the text so the patch blends in. On save, `pdf/erase_text.rs` removes the **original words from the page's own content**: each string the page draws is measured with its font's widths, and a string that lies mostly inside the edited area is replaced by an equal move, so the rest of the line stays in place. Editing text is therefore destructive, like a redaction: the old words are gone from the file, not just covered.
- **Redact.** Redactions are kept as annotations until you save, so they can still be undone. On save, the back end removes the marked words and image areas from the page's own content and draws the black boxes (`pdf/redact_stream.rs`), so the rest of the page keeps its selectable text. When it cannot tell what lies under a mark, it replaces the whole page with a picture that has the boxes burned in (`pdf/redact.rs`). A page that loses its text is better than a redaction that leaks ([why](https://github.com/alxbdn/EzReader/blob/main/docs/adr/0006-redaction-uses-a-picture-when-unsure.md)). Files redacted with a version before 1.7.7 can still hold original images: redact the original file again.
- **Stamps** are filled outlines drawn in the page content, the same shapes in the interface and the back end (`stamp-marks.ts`, `pdf/writer.rs`).
- **Crop** changes the page boxes; automatic margins come from the rendered page's content bounds.
- **Straighten.** You place the four corners of the skewed page; the interface computes the perspective transform and shows a live preview. On save, the page becomes the straightened picture, and its original text is written back **invisibly** (text render mode 3), rotated and stretched to the new geometry, so the page stays searchable and selectable. Existing annotations move with the page (`pdf/straighten.rs`).
- **Clean scan** (`pdf/clean_scan.rs`). Each page is measured for tilt and rotated, the paper is flattened to white, and dark scanner borders and dust are removed. Color and Gray darken pale ink while they keep the holes in letters open. Color stores the text as a sharp mask over a light picture of the background, which keeps the file small. Clean scan improves the ink that is there: it does not guess missing parts of letters.

---

## Managing pages

The side panel shows a thumbnail of every page.

- Select pages, then rotate, delete or export them (with undo and redo)
- Drag thumbnails to reorder pages, or use Ctrl+← and Ctrl+→
- Insert a blank page, insert another PDF, or add a PDF at the end to merge
- Drop a picture in the panel to add it as a page
- Drag pages out of the window to open them in a new window
- Extract selected pages to a new PDF, or split the document (every page, every N pages, or custom ranges)

**How it works.** Page edits are recorded in `page-editor.ts` as a list of *slots* (which source page goes where, with which rotation). On save, the back end rebuilds the page tree from those slots (`rearrange_pages`). The result is then rewritten as a single compact file and every object no page uses any more is pruned, so the new file carries nothing from the pages you left out: their text, images and annotations are removed, not hidden.

---

## Export, convert and OCR

| Feature | What it does |
|---------|--------------|
| Export images | Pages as PNG or JPEG at 96, 150 or 300 dpi |
| Flattened PDF | A copy with annotations and form fields burned into the page |
| Convert | Word (.docx), Excel (.xlsx), RTF, HTML, plain text or XML |
| Images to PDF | A set of pictures, one per page |
| Selectable text in scans | Words in scanned pages become selectable and copyable |
| Recognize text (OCR) | The page with the words found outlined, and the text ready to copy or to add to the PDF |

**How it works.**

- **Export images** are rendered by PDF.js at the chosen resolution and written by the back end.
- **Flattened PDF** merges each annotation's appearance into the page content and removes the interactive annotation (`pdf/flatten.rs`).
- **Convert.** The interface extracts the text of each page with PDF.js and rebuilds the structure from positions and sizes: paragraphs, headings (from font size relative to body text) and tables (from aligned columns) (`text-extract.ts`, `text-layout.ts`). The back end then writes the chosen format (`convert/`). Word and Excel files are written directly as ZIP + XML, with no office library. Pictures and the exact layout are not kept: the goal is editable text.
- **OCR uses the engine your system already has**, so it adds nothing to the download and nothing leaves your computer:
  - **Windows**: Windows.Media.Ocr, with the languages installed in Windows.
  - **macOS**: Apple's Vision framework, on Intel and Apple Silicon.
  - **Linux**: the PaddleOCR models used by RapidOCR, built into the app and run with ONNX Runtime (Latin-alphabet languages).
- **Selectable text in scans** (`live-text.ts`): when a page on screen has almost no real text, it is sent to OCR in the background, once, and the recognized words are laid out as an invisible, selectable text layer at their exact positions. Only the pages you actually look at are read.
- **Make searchable** (`pdf/ocr_layer.rs`) writes the recognized words into the PDF as invisible text over the scan, so other programs can search it too.

---

## Compress and protect

| Feature | What it does |
|---------|--------------|
| Compress | Lossless, Balanced or Maximum presets, or a target size; the estimated result is shown before saving |
| Password | Protect with a password (strength meter and tips), open protected PDFs, remove protection |
| Certificate signature | Sign with a `.p12` or `.pfx` file, or with a certificate of Windows or a smart card |
| Watermark | Burn a text into a copy, with the date and a unique code; identify that copy later |

**How it works.**

- **Compression** (`pdf/compress.rs`, `commands/compress.rs`): *Lossless* recompresses streams, strips metadata and removes unused objects without touching pictures. *Balanced* (150 dpi, JPEG quality 75) and *Maximum* (96 dpi, quality 55) also resample and re-encode pictures. *Target size* walks a ladder of eight settings, from 300 dpi down to 72 dpi, and keeps the first result under your target, or the smallest it found. It runs in the background with a progress bar and can be cancelled. The file is written atomically, so a cancelled or failed run never leaves a broken PDF.
- **Password protection** uses **AES-256** (PDF encryption revision 6) with a random file key from the system's secure random source (`commands/security.rs`). Opening a protected PDF decrypts it into a temporary copy that is deleted when the app closes.
- While a file is protected, editing tools that would need to rewrite it are disabled until the protection is removed (`read-only.ts`).
- **Certificate signatures** (`pdf/pades.rs`, `pdf/cert_store.rs`) follow the PAdES format with SHA-256 and are added as an incremental update. Windows certificates sign through the Windows key store, so a smart card never gives out its key. On macOS and Linux, a `.p12` file needs the `openssl` command and an RSA certificate.
- **Watermarks** (`watermark.ts`, `copy-tracking.ts`) turn the marked pages into pictures, so the text cannot be removed or selected. The list of copies made stays on your computer, and *Identify a watermarked copy* only knows copies made there.

---

## Printing

Choose the printer, pages, copies, orientation and scale. Pages are rendered by PDF.js and sent to the printer by the back end (`commands/print.rs`): through the Windows print spooler on Windows, and through CUPS (`lp`) on macOS and Linux. You can also print from the command line with `ezreader --print file.pdf`, or make a PDF without a window: see the [command line guide](https://github.com/alxbdn/EzReader/blob/main/docs/command-line.md).

---

## Settings and system integration

- Light, dark or system theme; default zoom; page brightness
- **20 interface languages**, switched instantly (`i18n.ts`)
- **Windows**: set EzReader as the default PDF viewer from Settings, without administrator rights
- **Windows (setup and Store versions)**: PDF thumbnails in File Explorer, pages in the preview pane (Alt+P), and **Quick look**: select a PDF in Explorer and press Space to preview it

**How it works.** The Explorer features come from a separate add-in (`src-tauri/shell-ext/`) that draws pages with the PDF engine built into Windows, so they work even when EzReader is not running. Quick look is a small helper that starts with Windows when turned on, takes the Space key only while Explorer's file list has focus, without a keyboard hook, and leaves every other key and selection alone. See [Architecture](Architecture#windows-explorer-add-in-src-taurishell-ext).

---

## Updates

At startup EzReader asks GitHub for the latest version number, the only request it ever makes. The home screen then shows a green check, or an **Update** button.

**How it works** (`commands/update.rs`). Where the install allows it, the new version is downloaded in the background, checked against the SHA-256 that GitHub publishes, and installed silently **when EzReader closes**:

| Install | How it updates |
|---------|----------------|
| Windows setup | The downloaded installer runs silently after the app closes |
| Linux portable | The new file is put in place of the old one and starts next time |
| Microsoft Store | Downloaded and installed through the Store |
| macOS with Homebrew | `brew upgrade` runs after the app closes |
| macOS disk image | The new app is copied over the old one after the app closes |
| Linux `.deb` | The package is downloaded and installed with `apt-get` after you enter your password, then EzReader restarts |
