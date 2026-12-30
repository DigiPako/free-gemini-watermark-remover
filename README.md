# Free Gemini Watermark Remover · DIGIPAKO

[Open the editor](https://digipako.github.io/free-gemini-watermark-remover/) · [DIGIPAKO tools](https://digipako.github.io/)

Free browser-based editor for small visible corner marks on images and short videos you have permission to edit.
Demo - https://digipako.github.io/free-gemini-watermark-remover
## Features
- Automatic and manual logo selection, adjustable gain, and localized cleanup.
- Auto Hide Logo and Clean Faint Outline.
- Before/after previews, zoom and image/video download.
- Image input: PNG, JPG and WebP; PNG export at source dimensions.
- Video input: browser-compatible MP4 or WebM; WebM export, up to 1080p and 60 seconds, with audio if supported.
- Selected media is processed in the browser. A procedural mask estimates the mark geometry and results may differ from an earlier calibrated version. Results vary; no exact restoration or invisible watermark removal is promised.

## Deploy on GitHub Pages
1. Upload the contents of this folder to the repository root on branch main.
2. In Settings → Pages, select Deploy from a branch, main, /(root).
3. Keep all files together and wait for a successful Actions deployment.
4. The project sitemap is https://digipako.github.io/free-gemini-watermark-remover/sitemap.xml. Use the separate homepage SEO files at the domain root if you operate the homepage repository.

## Source files
- index.html — app interface and page metadata
- style.css — responsive design
- main.js — independent procedural mask, adaptive processing and interactions
- about.html, contact.html, privacy-policy.html, terms-of-service.html, disclaimer.html — original information pages
- robots.txt and sitemap.xml — crawl and indexing support
- LICENSE — DIGIPAKO copyright notice

## Independent implementation
The mask is calculated from four concave circular arcs with anti-aliased edges. No external calibration asset or downloaded alpha template is embedded. DIGIPAKO is independent of Google.

The informational policy pages should be checked against the site operator’s actual practices before publishing.
