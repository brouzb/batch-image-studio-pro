# Batch Image Studio Pro

A standalone, zero-dependency, 100% offline client-side image studio for batch cropping, resizing, watermarking, and compression.

## Architecture & Principles

- **Single-File Portable App:** Runs directly from `index.html` in any modern desktop or mobile browser—no build step, server, or external CDN required.
- **Privacy First:** Every canvas operation, compression pass (`canvas.toBlob`), and ZIP packaging step executes locally in browser memory.
- **Non-Destructive Workflow:** Original files stay untouched; queue removal, clear-all, and setting resets are protected by a 5-second Undo banner.

## Core Capabilities

| Module | Features |
| :--- | :--- |
| **Queue & Input** | Drag-and-drop append, clipboard paste (`Ctrl+V`), keyboard navigation (`↑` / `↓`), inline filename editing, per-item removal |
| **Transform & Crop** | Non-destructive crop toggle, aspect ratio presets, symmetric/edge anchor modes, `Apply to All`, `-90°` / `+90°` rotate & horizontal flip |
| **Live Comparison** | Squoosh-style split comparison rendering the actual encoded output (`WEBP`, `JPG`, `PNG`) beside the source image |
| **Resize & Scaling** | Target width, target height, or original resolution with `Prevent upscaling` protection |
| **Watermark Engine** | Live high-DPI preview for text or image logos, 3×3 anchor placement, and angled tiled grid pattern |
| **Offline Export** | Single file download or pure-JS ZIP archive (`STORE` + IEEE CRC32 + UTF-8 filenames) with custom naming |

## Local Usage

1. Download the standalone `BatchImageStudioPro.html` from the latest **GitHub Release** (or clone this repository).
2. Double-click `index.html` to launch locally in your browser.
3. Drop images or paste screenshots directly into the studio.

## Release Workflow

Every push to `main` or version tag (`v*.*.*`) triggers `.github/workflows/offline-audit.yml` to verify:
- Zero external `<script>` or stylesheet dependencies
- Valid inline JavaScript syntax across all script blocks