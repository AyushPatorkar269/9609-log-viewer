<p align="center">
  <img src="logo.jpg" alt="Paraducks 9609" width="130">
</p>

<h1 align="center">Paraducks 9609 — Log Viewer</h1>

A static, GitHub-Pages-hosted viewer for **FRC team 9609 (Paraducks)** robot logs — no AdvantageScope
desktop install needed. It runs entirely in the browser using **AdvantageScope Lite** (the web
build of AdvantageScope). Logs live in a separate storage repo (one per season,
`AyushPatorkar269/logs-9609-2026`); the site reads that repo's index at runtime and each browser downloads
only the log it opens, via a shareable link.

> **Rename the org:** everywhere you see `TIS-FRC`, replace it with your actual GitHub organization
> name. It appears in `site.config.json` (`logSources[].repo`) and in this README. If you deploy
> under a personal account, use `<your-username>/logs-9609-2026` instead.

## How it works

`npm run build` downloads the pinned AdvantageScope Lite release (`lite.config.json`), extracts its
static site (no fork, no recompiling), and injects a small shim (`site/viewer-shim.js`) that
replaces the Python server endpoints (`assets`, `logs`, `logs/<name>`) with static files:

- `dist/` landing page (`site/`), `dist/viewer/` patched Lite, `dist/viewer/assets/` bundled +
  custom assets with a generated `index.json`.
- `site/log-index.js` merges the log lists of every source in `site.config.json` `logSources`
  (read from `raw.githubusercontent.com`) plus any logs bundled in this repo's `logs/`, and
  fetches/gunzips logs in the browser (`DecompressionStream`).
- Deep links are `viewer/?log=<path>`, where the path starts with the source's `folder`
  (e.g. `2026/W1-Chennai/Quals/...`); local files opened from the landing page go through
  IndexedDB (`viewer/?local=<id>`) and are never uploaded.

## Setup

1. Create a public GitHub repo named `9609-log-viewer` (under the `TIS-FRC` org) and push this
   folder to `main`.
2. Repo **Settings > Pages > Source: GitHub Actions**.
3. The workflow in `.github/workflows/deploy.yml` builds and deploys on every push. Your site
   appears at `https://<org>.github.io/9609-log-viewer/`.

Edit `site.config.json` to change the site title and team number, the log sources, and bundled
asset folders to leave out (`excludeBundledAssets`, saves Pages space).

## Adding logs

Push them to the season's storage repo `AyushPatorkar269/logs-9609-2026` (see its README); its Action gzips
them and regenerates its `index.json`, and they appear on the site a few minutes later **without
rebuilding this repo**.

New season: create `logs-9609-2027` from the storage repo's tooling (`scripts/`, `.github/`,
README, no logs) and add it to `logSources`:

```json
"logSources": [
  { "repo": "AyushPatorkar269/logs-9609-2027", "branch": "main", "folder": "2027" },
  { "repo": "AyushPatorkar269/logs-9609-2026", "branch": "main", "folder": "2026" }
]
```

A source can also be `{ "url": "https://host/dir/", "folder": "..." }` for any static host that
sends CORS headers and has the same `index.json` format.

## Other TIS teams (7539, 8570, ...)

This repo is team 9609's viewer. Each team gets its own copy:

1. Copy this folder to `7539-log-viewer`.
2. In `site.config.json`, change `title` to `"Team 7539 Log Viewer"`, `teamNumber` to `7539`, and
   the `logSources[].repo` to `AyushPatorkar269/logs-7539-2026`.
3. Create the storage repo `AyushPatorkar269/logs-7539-2026` (copy `logs-9609-2026`, empty its `logs/`).
4. Deploy the same way.

See `../SETUP-GUIDE.md` for the full step-by-step.

## AdvantageScope layouts (Paraducks / Dhol Badak)

The `layouts/` folder holds our AdvantageScope layouts exported from the **Dhol Badak** robot code
(latest: `AdvantageScope 19-4-2026.json`). They're also published on the site under
`layouts/` so anyone can grab them.

To use one: open a log in the viewer, then in AdvantageScope **File → Import Layout…** and pick the
downloaded `.json`. You'll get our preferred tabs (odometry, swerve states, vision, mechanisms).

## Custom robots, fields, joysticks

Add folders to `assets/` (see `assets/README.md`). To show the real Paraducks robot in 3D, export a
`.glb` of the robot and add `assets/Robot_9609/config.json` + `model.glb` (see `assets/README.md`).

## Upgrading Lite

Edit `lite.config.json` to a newer release tag and run `npm run build`. The build fails loudly if
the Lite markup no longer matches the injection anchors. Re-verify the shim against the new bundles:
it relies on the same-origin `assets` / `logs` fetches in `bundles/main.js`, the hub's
`window.messagePort`/`open-files` message, `window.assets`, and `window.electron.getFilePath` in the
hub's drop handler.

## Local development

```
npm install
npm run build     # use NODE_OPTIONS=--use-system-ca if behind a TLS-inspecting proxy
npm run serve     # http://localhost:8080
```

## Limits

- Storage repos: 100 MB per (gzipped) file; keep each under ~5 GB. `raw.githubusercontent.com`
  caches for ~5 minutes and isn't a CDN, so very heavy traffic could be throttled.
- GitHub Pages: 1 GB site (build warns above 95 MB per file / 900 MB total).
- The entire log is downloaded into the browser before opening.
- `.hoot` and `.revlog` are not supported; no live NetworkTables connection (that's what Elastic is
  for — see `../SETUP-GUIDE.md`).
- Lite is an alpha release; it shows its own welcome dialog.

## Attribution

Viewer powered by AdvantageScope Lite, BSD-3-Clause, (c) Littleton Robotics. License texts are
published with the site (`LICENSE-AdvantageScope.txt`, `ThirdPartyLicenses.txt`). The site is not
affiliated with or endorsed by Littleton Robotics. This setup is adapted from the open-source
[WHS-FRC-3467/log-viewer](https://github.com/WHS-FRC-3467/log-viewer) project (team 3467).
