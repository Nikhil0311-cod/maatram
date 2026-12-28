<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/icon-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/icon-light.svg" />
    <img alt="Maatram" src="./assets/icon-dark.svg" width="120" height="120" />
  </picture>

  <h1>Maatram</h1>

  <p><strong><em>Change never changes.</em></strong></p>
  <p>A blazing-fast <strong>Rust-powered</strong> app to convert, edit, compress, scrub &amp; organize PDFs, docs, slides, spreadsheets, images, audio &amp; video — <strong>100% offline.</strong></p>

  <p>
    <img alt="Beta" src="https://img.shields.io/badge/Beta-v0.2.0--beta.3-5B7CFA?style=for-the-badge" />
    <img alt="Built in Rust" src="https://img.shields.io/badge/Built%20in-Rust-000000?style=for-the-badge&logo=rust&logoColor=white" />
    <img alt="Windows x64" src="https://img.shields.io/badge/Windows%2010%2F11-x64-0078D4?style=for-the-badge&logo=windows&logoColor=white" />
    <img alt="100% Offline" src="https://img.shields.io/badge/100%25-Offline-10B981?style=for-the-badge" />
    <img alt="48h Fix Promise" src="https://img.shields.io/badge/Fixes%20%26%20Requests-48%20Hours-7C3AED?style=for-the-badge" />
  </p>

  <p>
    <a href="https://github.com/Nikhil0311-cod/maatram/releases/tag/v0.2.0-beta.3">
      <img alt="Download Beta for Windows x64" src="https://img.shields.io/badge/Download%20Beta%20(Windows%20x64%20%E2%80%A2%208.1%20MB)-5B7CFA?style=for-the-badge&logo=windows&logoColor=white" />
    </a>
    &nbsp;
    <a href="https://github.com/Nikhil0311-cod/maatram/releases/latest">
      <img alt="All Releases" src="https://img.shields.io/badge/Release%20Notes%20%26%20Checksums-18181B?style=for-the-badge&logo=github&logoColor=white" />
    </a>
  </p>

  <p><sub><strong>Beta Release (`v0.2.0-beta.3`):</strong> Fast, tested, and ready for daily use — keep backups for mission-critical files while we polish toward v1.0.</sub></p>
</div>

---

## Game-Changing Highlights

Three flagship capabilities that make **Maatram** stand apart from every other desktop converter:

1. **Multi-Format File Normalizer** — Drop PDFs, Word docs, PowerPoint decks, spreadsheets, and images **together in a single batch** and normalize everything into one unified format (or combine every mixed file into **one clean merged PDF**) in one click.
2. **Sejda-Style Inline PDF Editing** — Click **any line** on a PDF to edit it in place at exact coordinates, drag to draw & resize new text boxes like Windows Screenshot, and save cleanly with **zero duplicated or interleaved text** while preserving colors, tables, and layout.
3. **File-Wide Smart Font Studio** — Remap **titles, subtitles, body, and captions across an entire PDF** (or drop custom `.ttf` / `.otf` / `.woff2` fonts with live preview) without turning subset-encoded PDFs into gibberish.

---

## Why Maatram?

Most file converters make you upload private files to ad-heavy websites, pay monthly subscriptions, or juggle five clunky apps. **Maatram** replaces all of them in a single **8.1 MB** native Windows app.

- **Zero uploads. Zero accounts. Zero ads.** Everything runs locally in Rust + native C++ (`PDFium`).
- **Always-Preview workspace.** Your live file stays centered on every tab while every control sits neatly in the right sidebar.
- **Built & verified with real-world files.** **`100 / 100`** automated Rust atomic-oracle & regression tests pass across PDF, Office, Presentations, Images, Video, and Audio, plus **`98 / 98`** verified IPC commands.

<br/>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/maatram-dark.jpg" alt="Maatram Dark Mode" width="100%" />
      <br/><sub><strong>Dark Mode</strong> — Sculpted Obsidian Neumorphism</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/maatram-light.jpg" alt="Maatram Light Mode" width="100%" />
      <br/><sub><strong>Light Mode</strong> — Clean Tactile Daylight Studio</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/beta-convert-dark.jpg" alt="Maatram Beta Always-Preview Convert" width="100%" />
      <br/><sub><strong>Always-Preview Convert</strong> — Live page preview + full format matrix</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/beta-sanitize-dark.jpg" alt="Maatram Beta Sanitize & Hygiene" width="100%" />
      <br/><sub><strong>Sanitize &amp; Hygiene</strong> — Metadata X-Ray, text hygiene &amp; LCS diff</sub>
    </td>
  </tr>
</table>

---

## What's New in `v0.2.0-beta.3`

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/highlights-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/highlights-light.svg" />
    <img alt="Maatram Beta Highlights" src="./assets/highlights-dark.svg" width="100%" />
  </picture>
</div>

<br/>

- **Built-In Stream / OS / Arch-Aware GitHub Auto-Updater** — Automatically checks GitHub Releases matching your **exact version stream** (`beta`) and **exact platform/arch variant** (`win64`), surfaces a sleek top-bar notifier pill, verifies `SHA256SUMS.txt`, and updates & restarts seamlessly from **Settings → Updates**.
- **Video Pro Studio** — Stream & GPS X-Ray (HDR/10-bit detection), 1-click lossless metadata scrub, instant container remux (`MP4`, `MKV`, `MOV`, `TS`, `M4V`), mixed-codec merge with automatic `concat` filtergraph fallback, frame stills extractor (`JPG`/`PNG`), and playback speed (`0.25×–4.0×`).
- **Audio Pro Studio** — Interactive 96-bar peak waveform visualizer, ID3/Vorbis X-Ray & cover-art detection, lossless tag scrub, audio merge, and Audio FX (fade-in/out, silence trim, `0.5×–2.0×` speed).
- **Universal Privacy Shield & Smart Workflows (Recipes)** — Live Share-Readiness badge across Presentations, Images, Video, and Audio, plus 5 one-click offline multi-step pipelines.
- **Apple-Inspired Spring Motion, Haptics & Crisp Taskbar Icon** — Smooth spring curves, Spotlight `Ctrl+K` reveal, optional Web Audio micro-haptics, `overscroll-behavior: none` (zero UI juggling), and a razor-sharp full-bleed Windows taskbar icon.

---

## One App. Six Studios.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/studios-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/studios-light.svg" />
    <img alt="Maatram Studios: PDF, Documents, Slides, Images, Audio & Video, Batch" src="./assets/studios-dark.svg" width="100%" />
  </picture>
</div>

<br/>

| Studio | What you can do |
| :--- | :--- |
| **PDF** | Live preview, inline edit, drawable text boxes, **file-wide Smart Font Studio**, **AES-256** lock, true bitmap redaction, sign, watermark/Bates, offline OCR, Target-KB compress, Split-Slider compare, merge, split, rotate, reorder, and **23+ format exports** |
| **Docs & Sheets** | `DOCX`, `DOC`, `ODT`, `RTF`, `HTML`, `MD`, `TXT`, `EPUB`, `TEX`, **`XLSX`, `ODS`, `CSV`, `CSV (;)`, `TSV`, `JSON`** — GFM Markdown ↔ DOCX, Spreadsheet Hygiene, Text Hygiene (`LF`/`CRLF`, BOM, dedupe, sort), LCS diff, merge, split, sanitize |
| **Presentations** | **All 11 types** (`PPTX`, `PPT`, `PPTM`, `PPSX`, `PPSM`, `PPS`, `POTX`, `POTM`, `POT`, `ODP`, `FODP`) — thumbnails, speaker notes badge & export, **Deck X-Ray**, global font swap, media compress, sanitize, safe media extract, deck LCS diff, SmartArt replace |
| **Images** | **21 formats** (`JPG`, `PNG`, `WebP`, `AVIF`, `HEIC`, `JXL`, `TIFF`, `TGA`, `PPM`, `PCX`, `EXR`, `BMP`, `GIF`, `ICO`, `SVG`, lossless **`QOI`**, `PSD`/`DDS` read) — EXIF auto-orient, white alpha matte, Target-KB compress, Edit tab, Before/After Split Slider, lossless EXIF/GPS scrub, multi-image → PDF |
| **Audio & Video** | 17 audio formats + 9 video containers — **waveform visualizer**, Audio FX, Stream/GPS X-Ray, lossless remux/merge/scrub, HandBrake-class presets, editable FPS, filters, subtitle burn-in, frame stills, speed *(optional one-click FFmpeg download in Settings → Modules)* |
| **Batch Normalizer** | Drop mixed file types together to normalize in one shot — or combine everything into a single PDF |

---

## Try It in 30 Seconds

1. **[Download `Maatram-v0.2.0-beta.3-win64.zip`](https://github.com/Nikhil0311-cod/maatram/releases/tag/v0.2.0-beta.3)** (`8.1 MB`) and extract it.
2. Double-click **`maatram-desktop.exe`** *(keep `pdfium.dll` in the same folder)*.  
   <sub>If Windows SmartScreen appears on this unsigned Beta build, click **More info → Run anyway**.</sub>
3. Drop any file in — or open **Settings → Modules** to enable Audio, Video & Pro Images. Future `beta` (`win64`) updates will notify you automatically in the top bar.

---

## 48-Hour Fix Promise

Found a bug or missing a format? **Any feature request or bug fix will be fixed within 48 hours.**

- **[Report a Bug](https://github.com/Nikhil0311-cod/maatram/issues/new?template=bug_report.md)** · **[Request a Feature](https://github.com/Nikhil0311-cod/maatram/issues/new?template=feature_request.md)**

<details>
  <summary><strong>Beta notes &amp; SHA-256 verification</strong></summary>
  <br/>

  - Windows **x64** only (unsigned Beta build).
  - `PSD` and `DDS` are read-only; `QOI` is full read/write in pure Rust.
  - AI ONNX watermark inpainting is planned for a future release.
  - Verify downloads with [`SHA256SUMS.txt`](https://github.com/Nikhil0311-cod/maatram/releases/download/v0.2.0-beta.3/SHA256SUMS.txt).
  - `Maatram-v0.2.0-beta.3-win64.zip` SHA-256: `d14d4e134bc66d48f5f594428d05af89676e1646f780b68da35e278ee0b25d5c`
</details>

---

<p align="center">
  <sub>
    🔒 <strong>Proprietary — All Rights Reserved</strong> (Free Beta Binary · Closed Source) ·
    <a href="./LICENSE">License</a> ·
    <a href="./THIRD_PARTY_LICENSES.md">Third-Party Notices</a>
    <br/>
    Copyright © 2026 Nikhil Sharan · Unauthorized reverse engineering, decompilation, or automated/AI-assisted code extraction is prohibited.
  </sub>
</p>
