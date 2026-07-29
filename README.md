# cybertouch-vendor

Vendored, redistributable build binaries for reproducible Cybertouch Docker builds.

**Public on purpose.** The Railway/CI Docker build fetches these over
unauthenticated HTTPS. Integrity is guaranteed by a `sha256` pin in each
consuming Dockerfile, so a tampered or replaced asset **fails the build closed**
— it cannot poison the image. No source code and no secrets live here.

## Contents

### `ffmpeg-lgpl-n7.1.5` — FFmpeg n7.1.5 LGPL static (linux64)

- **Asset:** `ffmpeg-n7.1.5-10-g2aefd64d48-linux64-lgpl-7.1.tar.xz`
- **sha256:** `1a6f10b6da2085d5fd3b338c36fb71020bc4fe5fb4b1a83b70093fdf0452eff4`
- **License: LGPL v3** — built without `--enable-gpl` / `--enable-nonfree`. `LICENSE.txt` ships inside the tarball.
- **Provenance:** a byte-identical mirror of BtbN FFmpeg-Builds release `autobuild-2026-07-28-13-32`, asset of the same name. The sha256 above matches BtbN's published `checksums.sha256` for that asset.
- **Corresponding source (LGPL v3 §4/§6 — required because we redistribute the binary):**
  - FFmpeg source, tag `n7.1.5`: https://github.com/FFmpeg/FFmpeg/tree/n7.1.5
  - Build recipe / configure flags used to produce this binary (BtbN FFmpeg-Builds): https://github.com/BtbN/FFmpeg-Builds
- **Why mirrored:** BtbN garbage-collects dated autobuild releases after ~2–3 weeks. The engine Dockerfile previously pinned a BtbN URL directly; when the release was deleted upstream the pinned URL 404'd and every engine deploy failed the Docker build (silently — Railway keeps the last good image serving). Hosting the exact verified tarball here, under our control, removes that failure mode while the sha pin keeps integrity.

## ⚠️ Do not delete or make private

The engine Docker build depends on these release assets. Deleting a release,
renaming a tag, or making this repo private breaks **every future engine deploy**
(it fails closed at the download step). Treat releases here as production
infrastructure; keep old assets even after bumping to a newer FFmpeg.
