@AGENTS.md

# PDFusion: project brief

Read this first.

## What this is

PDFusion is a set of free PDF tools that run in the browser, with no backend. The same static export also ships as a Tauri desktop app for Windows and macOS. Owner: Asher Wertheim. The repository is public as a portfolio project, so code, docs and commit history must stay clean, professional and consistent.

- Web: https://pdfusion-tools.netlify.app, deployed by Netlify from `main`.
- Desktop: `.github/workflows/build-desktop.yml` builds installers on every push to `main` and updates the `latest-build` release.
- License: AGPL-3.0, because the app includes `mupdf`. Keep it that way while `mupdf` is a dependency.

## Working here

- `npm run dev`, `npm run build` (static export to `out/`), `npm run lint`.
- New work goes on a branch and into a PR. Nothing reaches `main` without Asher's OK.
- Files never leave the device. No network calls, no analytics, no third-party fonts. Keep `public/_headers` (CSP) strict.
- Netlify's free plan: each production deploy costs 15 of 300 monthly credits. `[skip netlify]` in a commit message skips the build, for changes that do not touch the app.

## Rules

- Writing (README, docs, commits): plain short sentences, no em dashes, no curly quotes, no marketing words.
- Never commit personal details: user names, private paths or private email addresses.
- Commit as Asher with his GitHub no-reply email: `256417061+asher-wertheim@users.noreply.github.com`.
