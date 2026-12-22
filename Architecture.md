# Architecture

EzReader is a [Tauri 2](https://tauri.app) desktop app made of two halves:

- a **TypeScript interface** that runs in the system webview (WebView2 on Windows, WKWebView on macOS, WebKitGTK on Linux), and
- a **Rust back end** that does all file and PDF work.

The two halves talk only through Tauri commands (IPC). The interface never touches the disk directly.

```mermaid
flowchart LR
  user([User]) --> ui
  subgraph webview["Webview (untrusted zone for document content)"]
    ui["Interface<br/>src/*.ts"] --> pdfjs["PDF.js<br/>rendering, text layer"]
  end
  ui -- "Tauri commands (IPC)" --> cmds
  subgraph rust["Rust back end (src-tauri/src)"]
    cmds["commands/*<br/>one module per area"] --> grants["grants.rs<br/>path allowlist"]
    grants --> engines["pdf/*, convert/*, ocr<br/>lopdf, image"]
    engines --> fs[(Files the user<br/>opened or picked)]
    cmds --> os["OS integration<br/>print, file association, update"]
  end
  os -- "HTTPS, version check only" --> gh[(api.github.com)]
```

## Why Tauri

Tauri uses the webview the operating system already ships, so the app does not bundle a browser engine. Combined with a Rust back end compiled for size (`opt-level = "s"`, LTO, stripped), this keeps the Windows installer around 6 MB and the memory use low, while the interface can still use PDF.js, the same renderer as Firefox.

## Front end (`src/`)

Plain TypeScript in strict mode, no UI framework, bundled by Vite.

| Area | Modules |
|------|---------|
| Rendering | `pdf-viewer.ts` drives [PDF.js](https://mozilla.github.io/pdf.js/) for pages, the text layer and form fields. `pdf-options.ts` turns document scripts off. |
| Document state | `document-session.ts` (file, unsaved changes), `annotation-session.ts` (annotations, undo and redo, redactions), `page-editor.ts` (page edits), `derived-files.ts` (new files made from the open PDF), `bookmarks.ts`, `pdf-search.ts` |
| Drawing | `canvas-overlay.ts` draws and edits annotations above each page; `annotation-geometry.ts` (positions and handles at every rotation), `annotation-editor.ts`, `signature-ink.ts`, `stamp-marks.ts` |
| Interface | `toolbar.ts`, `tool-row.ts`, `studio-panel.ts`, `page-sidebar.ts`, `doc-workspace.ts` (tabs), `side-tabs.ts`, `split-view.ts`, `diff-modal.ts`, the `*-modal.ts` dialogs, `context-menu.ts` |
| Books and web pages | `books.ts`, `epub-zip.ts`, `epub-book.ts`, `epub-reader.ts`, `epub-pages.ts` (A4 pages), `web-page-reader.ts`, `book-cbz.ts`, `book-text.ts`, `epub-pdf.ts` |
| Text | `text-extract.ts` and `text-layout.ts` (text and tables for conversion), `live-text.ts` (selectable text over scans), `font-match.ts` (fonts for text editing) |
| Back-end access | `tauri-bridge.ts` types the Tauri commands; `backend.ts` defines the interface to the back end and wires it to them, so the UI can be tested without Tauri |
| Languages | `i18n.ts` holds every interface string in 20 languages |

## Back end (`src-tauri/src/`)

| Area | Modules |
|------|---------|
| Commands | `commands/`, one file per area: `pdf.rs` (save annotations, rearrange, extract, split, straighten, redact, adjust), `security.rs` (passwords), `sign.rs` (certificate signatures), `print.rs`, `compress.rs`, `convert.rs`, `ocr.rs`, `book_pdf.rs`, `files.rs`, `dialog.rs`, `shell.rs` (links), `default_reader.rs` (default PDF app), `quick_look.rs`, `update.rs`, `window.rs` |
| Security gate | `grants.rs`: every command that touches a file checks its path against the files and folders the user opened or picked |
| PDF engines | `pdf/` on top of [lopdf](https://github.com/J-F-Liu/lopdf): `writer.rs` and `iso_annots.rs` (annotations), `annotation_layer.rs`, `flatten.rs`, `forms.rs`, `redact_stream.rs` and `redact.rs`, `erase_text.rs`, `compress.rs`, `straighten.rs`, `clean_scan.rs`, `ocr_layer.rs`, `pades.rs` and `cert_store.rs` (certificate signatures), `sysfont.rs` (system fonts, embedded as subsets), `fonts.rs` |
| Conversion | `convert/`: `.docx` and `.xlsx` (written by hand as ZIP + XML, no office library), RTF, HTML, text, XML |
| OCR | `ocr.rs` (Windows.Media.Ocr on Windows, Vision on macOS), `rapid_ocr.rs` (PaddleOCR models through ONNX Runtime on Linux) |
| Housekeeping | `tempfiles.rs` (temporary copies, removed at exit or after a crash), `error.rs` (coded errors the UI translates), `fsutil.rs` (atomic writes) |

## Windows Explorer add-in (`src-tauri/shell-ext/`)

A separate DLL, `ezreader_shell.dll`, loaded by File Explorer:

- a **thumbnail provider**: page 1 of each PDF as its icon,
- a **preview handler**: the pages in Explorer's preview pane (also used by PowerToys Peek).

It draws pages with the PDF engine built into Windows (`Windows.Data.Pdf`), so nothing extra is bundled. The setup installer registers it and the Store package declares it.

The same crate builds `ezreader-quicklook.exe`, the **Quick look** helper. When turned on in Settings it starts with Windows, follows the focus and takes the Space key only while Explorer's file list has focus ([why it has no keyboard hook](https://github.com/alxbdn/EzReader/blob/main/docs/adr/0008-quick-look-does-not-hook-the-keyboard.md)). It then reads the selection, and for a PDF opens a preview window. Any other selection gets its Space back.

## Data flow

1. The user opens a file (dialog, drag and drop, command line, "Open with"). The back end records it in the grants and the interface loads it through Tauri's asset protocol; PDF.js renders it.
2. Edits (annotations, page changes, form values) live in the interface sessions until the user saves. Nothing touches the file before that.
3. On save, the interface sends the edits to a command. The Rust engine writes a new PDF with lopdf to a temporary file, then replaces the original atomically.

## Security model

The document is treated as hostile input.

- **No document scripts**: PDF.js runs with JavaScript in PDFs disabled.
- **No network from the page**: the webview's Content Security Policy only allows the app's own files and the local asset protocol; there is no way for a page to fetch anything from the internet.
- **Path allowlist**: the back end refuses any path the user did not open or pick (`grants.rs`), so even a compromised interface cannot read arbitrary files.
- **Minimal decoders**: the `image` crate is built with only PNG, JPEG, WebP, GIF and BMP, so fewer decoders are reachable by a malicious file.
- **Panics stay contained**: a bug on a malformed PDF fails that one command, it does not close windows with unsaved work.
- **Fuzzing and hostile corpus**: the PDF and picture parsers are fuzzed with cargo-fuzz, and a corpus of malformed files runs in the tests.

More detail: the [security assurance case](https://github.com/alxbdn/EzReader/blob/main/docs/security/assurance-case.md) and the [OWASP Desktop Top 10 self-assessment](https://github.com/alxbdn/EzReader/blob/main/docs/security/owasp-desktop-top10.md).

## Build, test and release

```bash
npm install
npm run tauri dev      # run in development
npm run tauri build    # build the release app
```

| Layer | Where | Run with |
|-------|-------|----------|
| Interface unit tests | `src/__tests__/` | `npm test` (Vitest) |
| Interface flows in a browser | `tests/ui/` | `npm run test:ui` (Playwright, Tauri stubbed) |
| Rust unit tests | next to the code | `cargo test` |
| Hostile input and PDF corpus | `hostile_input_tests.rs`, `corpus_tests.rs` | `cargo test` |
| End-to-end on the real app | `tests/e2e/` | `npm run test:e2e` |
| Visual regression | `tests/visual/` | `npm run test:visual` |
| Load test (1,500 pages) | `tests/perf/` | `npm run test:perf` |
| Fuzzing | `src-tauri/fuzz/` | `cargo fuzz run <target>` |

GitHub Actions builds every release for Windows (installer, MSIX for the Store), Linux (`.deb`, AppImage, Flatpak, portable) and macOS (universal `.dmg`), and attaches them to one GitHub release with signed build provenance (SLSA), SBOMs and security and performance reports. The Homebrew tap updates its cask from that release.

The full reference lives in the repository: [architecture.md](https://github.com/alxbdn/EzReader/blob/main/architecture.md), with the [glossary](https://github.com/alxbdn/EzReader/blob/main/GLOSSARY.md) and the [decision records](https://github.com/alxbdn/EzReader/tree/main/docs/adr).
