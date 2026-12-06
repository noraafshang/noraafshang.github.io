# Nora Afshang — portfolio site

Static personal portfolio hosted on GitHub Pages. No build step, no framework, no dependencies.

## Layout
- `index.html` — the whole site: HTML, CSS (in `<style>` blocks per section) and a small inline script.
- `assets/img/` — figures, photos, headshot, journal covers (`toc-*.jpg`).
- `assets/video/` — particle-tracking clips as animated WebP (not MP4: mobile browsers block autoplay video).
- `.nojekyll` — tells GitHub Pages to serve files as-is.

## Conventions
- Keep everything in `index.html`; no external CSS/JS files. Fonts load from Google Fonts (IBM Plex Sans).
- Colors: ink `#121417`, accent red `#c81f37` (dark-mode `#ff5c72`), field `#07090c`. Light and dark themes both supported via `light-dark()`.
- Research projects are `<details class="pj">` cards: cover image + title + one-line overview in `<summary>`, full text and figures inside.
- Image paths are relative (`assets/...`). Never use absolute paths.
- Must work at 390px wide with no horizontal scroll. Check phone width after layout changes.
- Text is written in first person and was approved by Nora; do not reword research descriptions unless asked.
- Do not add the phone number, company logos or proprietary data.

## Publishing
- Repo: `<username>.github.io`, branch `main`, Pages source = "Deploy from a branch", folder `/ (root)`.
- After edits: commit with a short message and `git push`. The site updates in about a minute.
