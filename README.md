# Craft Apps – offline single-file builds (Windows / Chrome / Edge)

| File | App | Upstream release | Size |
|---|---|---|---|
| `VectorCraft-Offline.html` | VectorCraft | v0.25.3 | ~94 MiB |
| `SoundCraft-Offline.html`  | SoundCraft  | v0.21.0 | ~40 MiB |
| `LightCraft-Offline.html`  | LightCraft  | v0.22.0 | ~37 MiB |

## How to launch
1. Copy the `.html` file anywhere on your PC.
2. Double-click it (or drag it into Chrome / Edge). Wait a few seconds: the first load decompresses the app (VectorCraft takes the longest).
3. No internet, server, Node, Python, or installer is needed. A `.bat` launcher is not needed either.

Use a recent Chrome or Edge with WebGL2 (WebGPU is used automatically when available).

## What these files are
They are the **official, unmodified web releases**, repacked into one file each:
the WebAssembly app, JS glue, fonts and icons are embedded (gzip + base64) and unpacked in memory at start-up.
Only packaging code was added (redirecting file/worker loads to the embedded copies). The original releases were verified against the published SHA-256 sums.
Build scripts are in `build-scripts/` and run against the official `*-web-*.zip` release files.

## Tested (headless Chromium, `file://`, network switched off, no failed requests, no console errors)
- All three: boot, full UI renders, only requests are the file itself and its embedded data.
- **SoundCraft:** playback clock advances; add track; Save As -> `.scraftz` download; Bounce Mix -> WAV download; File > Import > Audio via file picker adds a track; localStorage/IndexedDB work.
- **VectorCraft:** new document, rectangle and ellipse drawing, Save -> `.vectorcraft` download, re-open of that file through the file picker, embedded fonts served, plug-in worker starts.
- **LightCraft:** library opens in OPFS storage, render worker starts, Import Photos via file picker (24 -> 25 photos).

## NOT tested / known limits (please check on your machine)
- No real GPU, speakers, microphone or Windows/Edge in my test environment (software rendering only), so performance and audible output are unverified.
- **SoundCraft web build has no recording and no native file dialogs** (stated by the upstream hosting notes). Recording is not available in this build; I could not test the microphone.
- VectorCraft: PDF/SVG/PNG export output files were not generated or inspected; only native `.vectorcraft` save/open was.
- LightCraft: export download and whether the library persists after closing/reopening the browser were not tested. Browsers may discard OPFS data under storage pressure; keep your original photos elsewhere.
- Browser storage on `file://` is shared per browser profile, keyed by app.
- Welcome screens contain links (Discord, getartcraft.com); they are links only and nothing loads from them.

## Full-feature alternative
The same releases ship native Windows builds (x64 portable ZIP and MSI) with recording and native file dialogs:
https://github.com/storytold/soundcraft/releases/tag/v0.21.0 (and `/vectorcraft/...v0.25.3`, `/lightcraft/...v0.22.0`).

Licence: apps are MIT OR Apache-2.0 (ArtCraft Team and Craft contributors); notices are embedded at the end of each file.
