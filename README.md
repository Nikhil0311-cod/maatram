> [!WARNING]
> **🧪 Early Alpha — Experimental Preview (Active Development · Expect Bugs)**
>
> Maatram is currently in **Early Alpha (`v0.1.0-alpha.1`)**. Features, layouts, and workflows are actively evolving and you may encounter rough edges or bugs. Please keep backups of important files while testing — **any feature request or bug fix will be fixed within 48 hours**.

# Maatram

**Your private, offline Windows desktop studio to convert, edit, compress, merge, split, redact, and normalize PDFs, Documents, Slides, Images, Audio, and Video — all in one fast native app.**

No cloud uploads. No file-size caps. No subscriptions. No ads or bundled bloatware.

<p align="left">
  <a href="https://github.com/Nikhil0311-cod/maatram/releases/tag/v0.1.0-alpha.1"><img alt="Early Alpha Release" src="https://img.shields.io/badge/Status-Early%20Alpha%20(v0.1.0--alpha.1)-orange?style=for-the-badge" /></a>
  <a href="./LICENSE"><img alt="Proprietary License" src="https://img.shields.io/badge/License-Proprietary%20--%20All%20Rights%20Reserved-red?style=for-the-badge" /></a>
  <img alt="Closed Source" src="https://img.shields.io/badge/Source-Closed%20Source%20(Binary%20Only)-lightgrey?style=for-the-badge" />
  <img alt="Windows 10/11 x64" src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D4?style=for-the-badge&logo=windows&logoColor=white" />
  <img alt="100% Offline" src="https://img.shields.io/badge/Privacy-100%25%20Offline%20%26%20Local-2EA043?style=for-the-badge" />
  <a href="https://github.com/Nikhil0311-cod/maatram/issues"><img alt="48h Fix Guarantee" src="https://img.shields.io/badge/Feature%20Requests%20%26%20Bug%20Fixes-Fixed%20in%2048%20Hours-6F42C1?style=for-the-badge" /></a>
</p>

> [!IMPORTANT]
> **🔒 Proprietary — All Rights Reserved (Free to Download & Test · Closed Source)**
>
> This public repository is for **binary releases, documentation, and tester feedback only**. Maatram's source code is proprietary and is **not** published here.

---

## Download Early Alpha (Windows x64)

| Release | Package | Contents |
| :--- | :--- | :--- |
| **[v0.1.0-alpha.1 (Early Alpha)](https://github.com/Nikhil0311-cod/maatram/releases/tag/v0.1.0-alpha.1)** | `Maatram-v0.1.0-alpha.1-win64.zip` | `maatram-desktop.exe` + `pdfium.dll` + license notices |
| Checksums | `SHA256SUMS.txt` | SHA-256 verification hashes |

### Quick Start (3 Steps)

1. **Download & extract** [`Maatram-v0.1.0-alpha.1-win64.zip`](https://github.com/Nikhil0311-cod/maatram/releases/tag/v0.1.0-alpha.1) into any folder. Keep `maatram-desktop.exe` and `pdfium.dll` together in the same folder.
2. **Launch `maatram-desktop.exe`.**  
   *Note: Because this is an unsigned Early Alpha build, Windows SmartScreen may show "Windows protected your PC". Click **More info → Run anyway**.*
3. *(Optional)* To unlock **Audio, Video, and Pro Image** conversions, open **Settings → Modules** inside Maatram and download FFmpeg locally in one click — no restart required.

> **Direct-open workflow:** After any conversion or edit finishes, click **Open File** right from the bottom status bar to open the exact output file immediately.

---

## Why Maatram?

Most everyday conversion tools force you into a painful trade-off:
- **Online converters** upload sensitive PDFs, resumes, and client docs to third-party servers, enforce file-size limits, and lock batch jobs behind paywalls.
- **Legacy desktop converters** hide simple tasks behind cluttered menus, adware installers, or confusing command-line flags.
- **Separate single-purpose apps** leave you juggling 5 different tools for PDFs, Word docs, slides, images, and video.

**Maatram brings all 6 workflows into one calm, fast, local-first Windows app:**
- **100% Offline & Private** — zero cloud uploads, zero accounts, zero telemetry, zero ads.
- **Native Desktop Speed** — powered by a compiled native engine (`PDFium`) with a sculpted Light & Dark **3D Neumorphism** interface.
- **Atomic Failsafe Saves** — writes to a sibling temp file, flushes to disk, and swaps atomically so originals never get corrupted.
- **Hardened & Sandboxed** — strict WebView CSP, HTML sanitization on previews, decompression/image-dimension caps, and automatic cleanup of child processes and temp files.

---

## What's Included (6 Unified Studios)

### 1. PDF Studio
- **Live Native Preview** with page navigation and zoom.
- **Sejda-Style Inline Text Editing** — click any line to edit directly in place with real font family, bold/italic weight, text RGB color, **sampled banner/header background color matching**, preserved table columns & checkboxes, and WinAnsi punctuation (`—`, `–`, smart quotes).
- **Cross-Page Find & Replace** across the whole PDF in one pass.
- **Convert PDF** to Images (`JPG`, `PNG`, `WebP`, `BMP`, `GIF`, `SVG`, `ICO`, `AVIF`, `HEIC`, `JXL`, `TIFF`, `TGA`, `PPM`, `PCX`, `EXR`) and Documents (`DOCX`, `PPTX`, `XLSX`, `RTF`, `ODT`, `ODP`, `ODS`, `EPUB`, `HTML`, `MD`, `TXT`, `TEX`, `PDF/A`).
- **Merge, Split & Rotate** — custom page ranges, every N pages, or extract all.
- **Smart Font Studio** — safe visual font restyling preserving original bold, italic, RGB colors, and background tints without glyph corruption.
- **Protect, Sign & Redact** — 128-bit RC4 PDF encryption/unlocking with permission bits, **content-destructive raster redaction**, visible signatures (text + optional PNG image), centered/tiled **watermarks & Bates numbering**, and vector watermark removal.
- **Utilities** — 3-tier compression (`lossless` / `balanced` / `smallest`), 6-toggle sanitize & repair, crop & N-Up/booklet imposition, and LCS line-by-line PDF comparison.

### 2. Document Studio (`DOCX`, `DOC`, `ODT`, `RTF`, `HTML`, `MD`, `TXT`, `EPUB`, `TEX`)
- High-fidelity cached previews, sanitized rich-HTML view, word/table/image stats, and metadata inspector.
- Convert to PDF, Office/Open formats, or page images.
- Merge multiple docs, split by paragraph count or per-page, XML-safe Find & Replace, and metadata sanitization.

### 3. Presentation Studio (`PPTX`, `PPT`, `PPTM`, `ODP`)
- Real slide thumbnails, rearrange/delete slides, merge decks, and split by ranges / every N slides / 1 PDF per slide.
- Convert to PDF, docs, slide images, `PPTX`, or `ODP`.
- XML-safe Find & Replace across slides and **SmartArt diagrams**.

### 4. Image Studio (Standard + Pro)
- **Decode:** `JPG`, `PNG`, `WebP`, `BMP`, `GIF`, `TIFF`, `TGA`, `PPM`, `ICO`, `SVG`, `AVIF`, `HEIC`, `JXL`, `EXR`, `PCX`, `PSD`, `DDS`, `QOI`.
- **Export:** All writable Standard + Pro formats above, plus `PDF`, `PPTX`, and `DOCX` with real embedded images.
- Lanczos3 resizing and automatic EXIF/GPS metadata stripping on re-encode.

### 5. Audio & Video Studio *(via optional FFmpeg module)*
- **17 Audio Formats:** `MP3`, `MP2`, `MPEG`, `M4A`, `AAC`, `ALAC`, `OPUS`, `OGG`, `FLAC`, `WAV` (16/24-bit), `AIFF`, `MKA`, `AC3`, `E-AC-3`, `WMA`, `AMR` with bitrate/VBR, sample rate, channels, gain, EBU R128 loudness normalization, trim, and split.
- **9 Video Containers + Audio Extraction:** `MP4`, `MKV`, `WebM`, `MOV`, `M4V`, `AVI`, `MPEG`, `TS`, `GIF` with `H.264`, `H.265`, `10-bit`, `AV1`, `VP9`, `MPEG-4/2`, GPU encoding fallback, and stream `Copy`.
- RF/CRF, Bitrate, Target-Size, and 2-Pass rate control; `CFR`/`VFR`/`Passthrough` FPS; crop, scale, rotate/flip, deinterlace, denoise, sharpen, grayscale, subtitle burn-in, chapters, cut, and split.

### 6. Cross-Type Batch Normalizer & Productivity
- Normalize mixed batches of PDFs, Docs, Slides, Images, Audio, and Video into one target format with collision-safe naming or **Merge all into 1 single PDF**.
- Persisted **Light & Dark 3D Neumorphism** themes, `Ctrl + K` Command Palette, Settings runtime health status, and live **Open File** / **Folder** actions in the status bar.

---

## Known Early Alpha Limitations

- Windows **x64** only (unsigned executable — SmartScreen warning expected on first run).
- `PSD`, `DDS`, and `QOI` are currently **read-only** (decode supported; export rejected).
- AI ONNX watermark inpainting (`mod-ai-studio`) is planned and not included in this build.
- Always double-check outputs and keep backups of important documents during Early Alpha.

---

## 48-Hour Feature Request & Bug Fix Commitment

Your feedback directly shapes Maatram! **Any feature request or bug fix reported on this repository will be fixed within 48 hours.**

- **[Report a Bug](https://github.com/Nikhil0311-cod/maatram/issues/new?template=bug_report.md)**
- **[Request a Feature](https://github.com/Nikhil0311-cod/maatram/issues/new?template=feature_request.md)**

If Maatram helps your workflow, please consider **starring this repo** ⭐ so more testers can discover it.

---

## License & Source Code

**🔒 Proprietary — All Rights Reserved (Free to Download & Test · Closed Source)**

Copyright © 2026 **Nikhil Sharan**. All rights reserved.

- You may freely download and evaluate the official compiled Windows binary during the Early Alpha period.
- The source code of Maatram is **proprietary and closed source** and is not publicly distributed or licensed.
- Redistribution, resale, modification, reverse engineering, decompilation, or automated/AI-assisted code extraction is not permitted without written permission.

See [`LICENSE`](./LICENSE) for full terms and [`THIRD_PARTY_LICENSES.md`](./THIRD_PARTY_LICENSES.md) for third-party component notices.
