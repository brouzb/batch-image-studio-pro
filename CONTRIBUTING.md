# Contributing to Batch Image Studio Pro

To keep this tool fast, private, and portable, contributions must follow three constraints:

1. **Single-File Architecture:** All HTML, CSS, SVG icons, and JavaScript remain self-contained in `index.html`.
2. **Zero Runtime Network Dependencies:** No CDN scripts, remote stylesheets, external fonts, or analytics. CI (`offline-audit.yml`) enforces this automatically.
3. **Smooth Performance:** Update queue rows in place during high-frequency interactions (sliders, crop drags) and revoke object URLs when files are removed.

## Submitting Changes

1. Fork the repository and create a branch (`feat/...` or `fix/...`).
2. Test `index.html` locally with DevTools Network set to **Offline**.
3. Open a Pull Request describing the change and how you tested it.