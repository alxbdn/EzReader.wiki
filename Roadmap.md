# Roadmap

The next big steps for EzReader, in rough order. Plans can change; the [issues](https://github.com/alxbdn/EzReader/issues) and [pull requests](https://github.com/alxbdn/EzReader/pulls) show what is in progress.

Whatever comes next keeps the [philosophy](Philosophy) intact: no account, no telemetry, no AI, nothing sent off the computer.

## 1. Unify the interface

EzReader grew feature by feature, and some tools still have their own way of showing options. The goal is one consistent interface everywhere:

- the same layout and controls for every tool in Read, Annotate and Edit,
- tool options and the list of annotations always in the same place,
- consistent dialogs, menus and context menus across Windows, macOS and Linux,
- the same look and behavior for PDFs and for books.

## 2. Improve performance

EzReader is already light; the aim is to make it feel instant even on very large or heavy files:

- faster opening of very large PDFs,
- lower memory use while scrolling and zooming through thousands of pages,
- faster saving, compression and conversion,
- the 1,500-page load test in CI kept as the guard against regressions.

## 3. Release on the Mac App Store

Today the macOS app is distributed through Homebrew and as a disk image, and it is not notarized. The next step is a signed, sandboxed build published on the **Mac App Store**, so it installs and updates like any other Mac app, with no Gatekeeper warning.

## 4. Release on iPadOS

Bring EzReader to the **iPad**, with the same local-only approach: read, annotate, sign and arrange PDFs on the device, with touch and Apple Pencil support. Tauri 2 supports mobile targets, so the Rust back end and most of the interface can be shared.

---

The repository also keeps a more detailed list of ongoing work (security, quality, more platforms) in [ROADMAP.md](https://github.com/alxbdn/EzReader/blob/main/.github/ROADMAP.md).
