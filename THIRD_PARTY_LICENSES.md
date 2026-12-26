# Third-Party Licenses & Notices

Maatram is **Proprietary Software — All Rights Reserved** (binary-only Early Alpha distribution; source code is not public). Below is the compliance and attribution summary for bundled/linked third-party runtime components used in the compiled Windows x64 build.

## Summary

- **Rust runtime libraries (Windows target):** 277 external crates
  - **GPL / AGPL / LGPL:** `0` crates
  - **Permissive (MIT / Apache-2.0 / BSD / ISC / Zlib / Unicode-3.0):** 272 crates
  - **Weak Copyleft (MPL-2.0, file-level, unmodified):** 5 crates (see below)
- **UI runtime libraries:** 199 packages
  - **GPL / AGPL / LGPL / MPL:** `0` packages
- **Native PDF Engine:** PDFium (`pdfium.dll`) — **Apache-2.0 / BSD-3-Clause**
- **Optional External Media Engine:** FFmpeg / FFprobe — **NOT bundled with Maatram**. Users who want Audio, Video, or Pro Image conversions can optionally download FFmpeg locally in one click via **Settings → Modules** inside the app (stored in `%LOCALAPPDATA%\Maatram\bin`).

## MPL-2.0 Crates (File-Level Copyleft — Unmodified)

The following crates are used unmodified as transitive dependencies via Tauri/WebView tooling:

1. `cssparser` (MPL-2.0)
2. `cssparser-macros` (MPL-2.0)
3. `dtoa-short` (MPL-2.0)
4. `option-ext` (MPL-2.0)
5. `selectors` (MPL-2.0)

Source code for each crate is available on [crates.io](https://crates.io).

## Key Direct Runtime Dependencies

- `tauri` (Apache-2.0 / MIT)
- `serde` / `serde_json` (MIT / Apache-2.0)
- `lopdf` (MIT)
- `pdfium-render` (MIT / Apache-2.0)
- `image` (MIT / Apache-2.0)
- `zip` (MIT)
- `md-5` (MIT / Apache-2.0)
- `base64` (MIT / Apache-2.0)
- `chrono` (MIT / Apache-2.0)
- `thiserror` (MIT / Apache-2.0)
- `rfd` (MIT)
- `react` / `react-dom` (MIT)
- `@tauri-apps/api` (MIT / Apache-2.0)
- `lucide-react` (ISC)
