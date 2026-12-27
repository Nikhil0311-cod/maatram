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
    <img alt="Beta" src="https://img.shields.io/badge/Beta-v0.2.0--beta.1-5B7CFA?style=for-the-badge" />
    <img alt="Built in Rust" src="https://img.shields.io/badge/Built%20in-Rust-000000?style=for-the-badge&logo=rust&logoColor=white" />
    <img alt="Windows x64" src="https://img.shields.io/badge/Windows%2010%2F11-x64-0078D4?style=for-the-badge&logo=windows&logoColor=white" />
    <img alt="100% Offline" src="https://img.shields.io/badge/100%25-Offline-10B981?style=for-the-badge" />
    <img alt="48h Fix Promise" src="https://img.shields.io/badge/Fixes%20%26%20Requests-48%20Hours-7C3AED?style=for-the-badge" />
  </p>

  <p>
    <a href="https://github.com/Nikhil0311-cod/maatram/releases/tag/v0.2.0-beta.1">
      <img alt="Download Beta for Windows x64" src="https://img.shields.io/badge/Download%20Beta%20(Windows%20x64%20%E2%80%A2%207.8%20MB)-5B7CFA?style=for-the-badge&logo=windows&logoColor=white" />
    </a>
    &nbsp;
    <a href="https://github.com/Nikhil0311-cod/maatram/releases/latest">
      <img alt="All Releases" src="https://img.shields.io/badge/Release%20Notes%20%26%20Checksums-18181B?style=for-the-badge&logo=github&logoColor=white" />
    </a>
  </p>

  <p><sub><strong>Beta Release (`v0.2.0-beta.1`):</strong> Fast, tested, and ready for daily use — keep backups for mission-critical files while we polish toward v1.0.</sub></p>
</div>

---

## Why Maatram?

Most file converters make you upload private files to ad-heavy websites, pay monthly subscriptions, or juggle five clunky apps. **Maatram** replaces all of them in a single **7.8 MB** native Windows app.

- **Zero uploads. Zero accounts. Zero ads.** Everything runs locally in Rust + native C++ (`PDFium`).
- **Always-Preview workspace.** Your live file stays centered on every tab while every control sits neatly in the right sidebar.
- **Built & verified with real-world files.** **`83 / 83`** automated Rust atomic-oracle & regression tests pass across PDF, Office, Presentations, and Images.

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

## Highlights — Built From Real User Requests

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/highlights-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/highlights-light.svg" />
    <img alt="Maatram Beta Highlights" src="./assets/highlights-dark.svg" width="100%" />
  </picture>
</div>

<br/>

- **One-click open from status bar** — Open the exact finished file straight from the bottom bar (no digging through folders).
- **Sejda-style inline PDF editing** — Click any line to edit at exact coordinates while keeping tables, colors, and layout clean.
- **Drawable & resizable text boxes** — Drag to draw new text boxes like Windows Screenshot and resize with corner handles.
- **Live Font Studio** — Drop custom fonts right in the sidebar, preview live, and safely remap fonts without turning PDFs into gibberish.
- **Always-Preview layout** — Live media preview stays in the center on every tool tab, with compact controls on the right.
- **Target-KB image compression & Squoosh-style split slider** — Hit strict portal caps (`50 KB`, `100 KB`, `200 KB`, `500 KB`) and compare pixels side by side with live PSNR.
- **Lossless EXIF & GPS scrubbing** — Strip camera/location data from `JPG` and `PNG` with zero pixel re-encoding.
- **Deck X-Ray & global font swap (all 11 PPT/ODP types)** — Audit fonts and media bloat, compress embedded images, strip notes/comments, export notes to Markdown, and diff decks.
- **Opt-in FFmpeg download** — Ships lean with zero GPL binaries; enable Audio, Video & Pro Images with one click in **Settings → Modules**.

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
| **PDF** | Live preview, inline edit, drawable text boxes, live font studio, **AES-256** lock, true bitmap redaction, sign, watermark/Bates, offline OCR, Target-KB compress, Split-Slider compare, merge, split, rotate, reorder, and **23+ format exports** |
| **Docs & Sheets** | `DOCX`, `DOC`, `ODT`, `RTF`, `HTML`, `MD`, `TXT`, `EPUB`, `TEX`, **`XLSX`, `ODS`, `CSV`, `CSV (;)`, `TSV`, `JSON`** — GFM Markdown ↔ DOCX, Spreadsheet Hygiene, Text Hygiene (`LF`/`CRLF`, BOM, dedupe, sort), LCS diff, merge, split, sanitize |
| **Presentations** | **All 11 types** (`PPTX`, `PPT`, `PPTM`, `PPSX`, `PPSM`, `PPS`, `POTX`, `POTM`, `POT`, `ODP`, `FODP`) — thumbnails, speaker notes badge & export, **Deck X-Ray**, global font swap, media compress, sanitize, safe media extract, deck LCS diff, SmartArt replace |
| **Images** | **21 formats** (`JPG`, `PNG`, `WebP`, `AVIF`, `HEIC`, `JXL`, `TIFF`, `TGA`, `PPM`, `PCX`, `EXR`, `BMP`, `GIF`, `ICO`, `SVG`, lossless **`QOI`**, `PSD`/`DDS` read) — EXIF auto-orient, white alpha matte, Target-KB compress, Edit tab, Before/After Split Slider, lossless EXIF/GPS scrub, multi-image → PDF |
| **Audio & Video** | 17 audio formats & 9 video containers — codecs (`H.264`/`H.265`/`10-bit`/`AV1`/`VP9`/`Copy`), RF/Bitrate/Target-Size/2-Pass, editable FPS, filters, subtitle burn-in, cut & split *(optional one-click FFmpeg download in Settings)* |
| **Batch** | Drop mixed file types together to normalize in one shot — or combine everything into a single PDF |

---

## Try It in 30 Seconds

1. **[Download `Maatram-v0.2.0-beta.1-win64.zip`](https://github.com/Nikhil0311-cod/maatram/releases/tag/v0.2.0-beta.1)** (`7.8 MB`) and extract it.
2. Double-click **`maatram-desktop.exe`** *(keep `pdfium.dll` in the same folder)*.  
   <sub>If Windows SmartScreen appears on this unsigned Beta build, click **More info → Run anyway**.</sub>
3. Drop any file in — or open **Settings → Modules** to enable Audio, Video & Pro Images.

---

## 48-Hour Fix Promise

Found a bug or missing a format? **Any feature request or bug fix will be fixed within 48 hours.**

- **[Report a Bug](https://github.com/Nikhil0311-cod/maatram/issues/new?template=bug_report.md)** · **[Request a Feature](https://github.com/Nikhil0311-cod/maatram/issues/new?template=feature_request.md)**

<details>
  <summary><strong>Beta notes &amp; SHA-256 verification</strong></summary>
  <br/>

  - Windows **x64** only (unsigned Beta build).
  - `PSD` and `DDS` are read-only; `QOI` is now full read/write in pure Rust.
  - AI ONNX watermark inpainting is planned for a future release.
  - Verify downloads with [`SHA256SUMS.txt`](https://github.com/Nikhil0311-cod/maatram/releases/download/v0.2.0-beta.1/SHA256SUMS.txt).
  - `Maatram-v0.2.0-beta.1-win64.zip` SHA-256: `4b0628238fa01de792b44563806ff09350f15758751401f5fe450a70edcd425d`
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
