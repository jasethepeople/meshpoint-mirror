# meshpoint-mirror

Static web build mirror: prebuilt production bundles plus a placeholder landing page. No source code and no build configuration are present.

Origin: the repo's GitHub homepage points at a Vercel deployment
(`https://meshpoint-mirror.vercel.app`), whose page metadata identifies it as a
mirror of `jgnztrz.autocoder.cc` captured with HTTrack Website Copier on
2026-08-19. The live deployment currently renders blank (empty React root, no
content), and nothing in the repo or the deployed page describes the original
site's purpose — the "meshpoint" name exists only in the deployment URL.

## Features

- Prebuilt frontend bundles under `static/js/` (React + router bundles, code-split chunks) and compiled CSS under `static/css/`
- `domsdk` / `edisdk` wrapper files (`.umd.min.js` + `.html` variants) at the root and under `background/`
- `index.html` is a placeholder page titled "Your Landing Page" with a "Welcome" card; the app's actual purpose cannot be determined from the repo

## Tech stack

HTML; bundled JavaScript (React bundles are present in `static/js/` as build artifacts). No source language or framework config is documented in the repo.

## Project structure

```
index.html            # placeholder landing page
background/           # domsdk + edisdk UMD bundles
static/js/            # production JS bundles
static/css/           # compiled CSS
static/svg/           # SVG assets
favicon.ico
```

## Status

Near-empty artifact repo. It is a static export/mirror of `jgnztrz.autocoder.cc`
(HTTrack capture, 2026-08-19, also deployed to Vercel), but with only bundles
and a placeholder entry page, the original site's purpose is not documented in
this repo, and the deployment renders blank.
