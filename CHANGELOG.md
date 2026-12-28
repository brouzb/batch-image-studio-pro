# Changelog

All notable changes to this project will be documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-29

### Added
- Unified offline single-file architecture (`index.html`) with Light & Dark Studio themes.
- Append-only file queue with `Ctrl+V` clipboard paste, per-item metadata updates, and 5-second Undo safeguards.
- Non-destructive crop stage with aspect ratio presets, rule-of-thirds overlay, `Apply to All`, rotation (`±90°`), and horizontal flip.
- Real-time Before/After split comparison powered by actual `canvas.toBlob` encoding.
- Watermark engine supporting text and logo overlays, 3×3 anchor grid, and configurable tiled diagonal pattern.
- Pure-JS offline ZIP archiver with CRC32 integrity and custom archive naming.