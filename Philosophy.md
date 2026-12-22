# Philosophy: local and simple

EzReader is built around two promises: **your documents never leave your computer**, and **the app stays simple**. Every design choice below follows from one of them.

## Local first, local only

A PDF is often the most private file people own: a contract, a pay slip, a medical record, an ID scan. Most PDF tools today want an account, upload files to a server to "convert" or "compress" them, or send them to an AI service. EzReader does none of that.

- **No account, no subscription.** You download it and it works, forever, for free.
- **No cloud processing.** Compression, conversion to Word or Excel, OCR, redaction, password protection, signing: all of it runs on your machine, in the Rust back end or with engines already built into your operating system.
- **No AI.** No document is ever sent to a model, local or remote. Text recognition uses the classic OCR engine of the system (Windows.Media.Ocr, Apple Vision) or small built-in models on Linux.
- **No telemetry.** No analytics, no crash reports, no usage counters.
- **One network request, and only one.** At startup EzReader asks GitHub for the latest version number, so the welcome screen can say whether you are up to date. That is the only time it goes online. The page that shows a PDF cannot reach the network at all (see [Architecture](Architecture#security-model)).
- **Temporary files are cleaned up.** Working copies, including decrypted ones, are deleted when the app closes, or on the next start after a crash.

Local also means it works offline, on a plane, behind a corporate firewall, or on a computer that will never be connected.

## Simple on purpose

EzReader aims to do the everyday PDF tasks well, not every task imaginable.

- **One small download.** About 6 MB for the Windows installer. The app reuses what the system already has (its webview, its OCR engine, its fonts, its PDF previewer on Windows) instead of bundling large runtimes.
- **Fast to open.** It starts in a moment and opens large PDFs quickly. Performance is checked in CI with a 1,500-page load test.
- **A home screen that says what it does.** Five clear entry points: Annotate & sign, Arrange pages, Protect & redact, Convert & compress, Quick look.
- **Three modes, not thirty toolbars.** Once a file is open: Read, Annotate, Edit. The side panel and the menus are the same in all three.
- **Every change can be undone.** Annotations and page edits have undo and redo, and nothing is written to the file until you save.
- **Safe by default.** Destructive actions really are destructive when they should be: a redaction removes the content under the black box, and an extracted page carries nothing from the pages left out.
- **Plain technology.** The interface is plain TypeScript with no framework; the back end is Rust. Fewer dependencies mean fewer things to break and fewer things to trust.

## What EzReader will not do

These are stable decisions, not features waiting for time:

- No sign-in, no cloud sync, no online storage.
- No AI assistant, summarizer or chat.
- No tracking of any kind.
- No ads, no paid tier, no feature locked behind a purchase.

EzReader is MIT-licensed and stays free. If it saves you time, you can [buy the author a coffee](https://www.buymeacoffee.com/alxbdn): it helps pay for things like Apple signing.
