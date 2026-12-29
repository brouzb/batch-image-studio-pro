# Batch Image Studio Pro

[![Live Demo](https://img.shields.io/badge/Live_Demo-Launch_Studio-1a73e8?style=for-the-badge)](https://brouzb.github.io/batch-image-studio-pro/)
[![Release](https://img.shields.io/github/v/release/brouzb/batch-image-studio-pro?style=for-the-badge&color=0f766e)](https://github.com/brouzb/batch-image-studio-pro/releases/latest)
[![Offline Audit](https://img.shields.io/github/actions/workflow/status/brouzb/batch-image-studio-pro/offline-audit.yml?style=for-the-badge&label=Offline%20Audit)](https://github.com/brouzb/batch-image-studio-pro/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-64748b?style=for-the-badge)](LICENSE)

A standalone, zero-dependency, **100% offline** browser studio for batch cropping, resizing, watermarking, and real-time compression comparison. Every pixel is processed locally in browser memory—nothing is ever uploaded.

**[Open Live Studio →](https://brouzb.github.io/batch-image-studio-pro/)** · **[Download Single-File HTML →](https://github.com/brouzb/batch-image-studio-pro/releases/latest)**

---

## Highlights

- **Single-File Portability:** Entire application lives in `index.html` with zero external scripts, fonts, or CDNs (verified automatically by CI).
- **Real Compression Split View:** Before/After slider renders the actual encoded output (`WEBP`, `JPG`, `PNG`) beside the original so you inspect real artifacts and exact byte savings before saving.
- **Fast Batch Workflow:** Drag-and-drop append, `Ctrl+V` clipboard paste, `Apply to All` crop ratios, `±90°` rotate & horizontal flip, and a pure-JS offline `.zip` packager (UTF-8 filenames + IEEE CRC32).
- **Non-Destructive & Safe:** Original files remain untouched; destructive actions (item removal, clear queue, reset) are protected by a 5-second Undo banner.

## Feature Matrix

| Module | Capabilities |
| :--- | :--- |
| **Queue & Input** | Drag-and-drop append, `Ctrl+V` clipboard paste, inline filename editing, per-item metadata, remove/clear with 5s Undo |
| **Crop & Transform** | Non-destructive crop toggle, rule-of-thirds overlay, aspect ratio presets, edge/symmetric anchors, `Apply to All`, `±90°` rotate & horizontal flip |
| **Compare & Themes** | Real-time Before/After split slider powered by `canvas.toBlob` + Light & Dark Studio themes |
| **Resize & Scaling** | Scale by Width, Height, or Original resolution with `Prevent upscaling` protection |
| **Watermark Studio** | Live high-DPI preview for text or logo watermarks, 3×3 anchor grid, and configurable diagonal tiled pattern |
| **Export & Naming** | `WEBP`, `JPG`, `PNG` presets + custom quality, optional `_WxH` suffix, filename lock, untouched original copy, and built-in offline `.zip` export |

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl` + `V` / `Cmd` + `V` | Paste image directly from clipboard into the queue |
| `↑` / `↓` | Switch to previous / next image in the queue |
| `Enter` / `Escape` | Confirm or dismiss modals |

## Offline Usage

1. Launch directly from **[GitHub Pages](https://brouzb.github.io/batch-image-studio-pro/)** (all processing stays in your browser), **or**
2. Download `BatchImageStudioPro.html` from the **[Latest Release](https://github.com/brouzb/batch-image-studio-pro/releases/latest)** and double-click it to run completely offline.

## Privacy & Verification

Every push to `main` and version tag runs [`.github/workflows/offline-audit.yml`](.github/workflows/offline-audit.yml) to verify zero external network dependencies and valid JavaScript syntax. See [`SECURITY.md`](SECURITY.md) for details.

## License

Released under the [MIT License](LICENSE).