# PDFusion

Free PDF tools that run in your browser: merge, split, organize, rotate, crop, compress, convert, watermark, add page numbers, and protect or unlock with a password. Your files never leave your device. There is no backend and nothing is uploaded.

![PDFusion with two PDFs open and the Merge tool selected](docs/screenshots/merge.png)

- **[Open PDFusion](https://pdfusion-tools.netlify.app)** in any modern browser.
- **[Download the desktop app](https://github.com/asher-wertheim/PDFusion/releases/tag/latest-build)** for Windows or macOS. Same app, works offline.

## Tools

| Group | Tools |
| --- | --- |
| Combine and split | Merge PDF, Split PDF |
| Edit pages | Organize pages, Rotate pages, Crop margins, Page numbers, Add watermark |
| Convert | PDF to JPG, Images to PDF |
| Size and security | Compress PDF, Protect PDF, Unlock PDF |

Add your files, pick a tool, then download one file or a zip. Undo and redo work across tools, so you can combine several steps.

![The start screen: add files, pick a tool, save the result](docs/screenshots/start.png)

## Privacy

- Every file is processed on your device. There are no API routes and no server.
- The fonts are self-hosted, so the browser never contacts a third party.
- A strict Content Security Policy (`public/_headers`) blocks requests to other sites.

## How it works

- [`pdf-lib`](https://pdf-lib.js.org/) handles structural edits: merge, split, organize, rotate, watermark, page numbers and images to PDF.
- [`pdf.js`](https://mozilla.github.io/pdf.js/) renders pages for thumbnails, PDF to JPG and compress.
- [`mupdf`](https://mupdf.readthedocs.io/) (WebAssembly) handles password protect and unlock, because `pdf-lib` has no encryption.
- Heavy `pdf-lib` and `mupdf` work runs in a Web Worker (`workers/pdf.worker.ts`), so the page stays responsive. `pdf.js` runs on the main thread because it needs a real `<canvas>`.

**Tech:** Next.js (static export), React, TypeScript, Tailwind CSS, pdf-lib, pdf.js, mupdf, Tauri, Netlify.

## Design

The look is "paper and ink": a warm paper background, near-black ink for structure and text, and the logo's red as the one action color. The fonts are Bricolage Grotesque and Figtree. Design tokens live in `app/globals.css`, and shared parts (Button, Alert, form fields, Toast) in `components/ui/`. Tap targets are at least 40 px tall, and primary actions 56 px.

## Build from source

You need Node.js 20 or later.

```bash
npm install
npm run dev     # http://localhost:3000
npm run build   # static export to out/
```

The build is a fully static export (`output: 'export'` in `next.config.ts`), so any static host works. Security headers live in `public/_headers`, which Netlify applies. Other hosts need their own equivalent.

| Path | Contents |
| --- | --- |
| `app` | Pages and global styles |
| `components` | The workspace, tool panels and shared UI |
| `lib/pdf` | One file per PDF operation |
| `workers` | The Web Worker for heavy PDF work |
| `src-tauri` | The desktop app (Tauri) |
| `.github/workflows` | Builds the desktop installers on every push to `main` |

## Desktop app

The same static export is packaged as a desktop app with [Tauri](https://tauri.app/). It needs the Rust toolchain, and on Windows the MSVC C++ build tools.

```bash
npm run tauri dev     # desktop window against next dev
npm run tauri build   # runs npm run build, then bundles the installers
```

The installers are in `src-tauri/target/release/bundle/`. There is no separate UI code: the web app and the desktop app use the same `app/`, `components/` and `lib/`. Netlify deploys the web app on every push to `main`, and [a GitHub workflow](.github/workflows/build-desktop.yml) builds Windows and macOS installers and publishes them to the rolling [`latest-build` release](https://github.com/asher-wertheim/PDFusion/releases/tag/latest-build).

The macOS build is not notarized, so the first launch needs right-click > **Open**. The release has a `.dmg` (drag to Applications) and a `*-macos.app.zip` (unzip and run, no install).

### What differs on desktop

The UI is the same as the web app to the web app, but the webview underneath differs, so a few things are handled on the Rust side (`src-tauri/`):

- **Downloads.** The main window is created in `src-tauri/src/lib.rs` (its entry in `tauri.conf.json` has `"create": false`) with a download handler. macOS's WebKit view cancels every download unless one is registered, so without it "Download" would silently do nothing there. Files are saved to the user's Downloads folder (existing names get ` (1)`, ` (2)` and so on). The webview shows no download UI of its own, so the page raises a toast when a download starts.
- **File drops.** `dragDropEnabled` is `false` so the page's own drag-and-drop works on Windows; otherwise Tauri intercepts OS file drops.
- **Window size.** The minimum width (1024px) matches the three-column layout's breakpoint, so the desktop app never falls into the stacked small-screen layout.

## How it was built

PDFusion started as a set of separate tool pages and became one workspace where files stay open across tools. I made the product and design calls. The code was written with [Claude Code](https://claude.com/claude-code), an AI coding assistant.

## License

PDFusion is free software under the [GNU Affero General Public License v3.0](LICENSE), because it includes `mupdf`, which uses the same license. Copyright (c) 2026 Asher Wertheim.
