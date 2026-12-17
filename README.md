# Academic website

Static site, plain HTML + CSS, no build step, served by GitHub Pages.

## Structure

- `index.html` — about
- `research.html` — research overview
- `publications.html` — publication list
- `dissemination.html` — presentations, posters, tutorials and outreach
- `cv.html` — full CV (prints cleanly to PDF via Ctrl-P → Save as PDF)
- `404.html` — custom not-found page (styles inlined on purpose)
- `assets/css/styles.css` — the single stylesheet; edit `:root` to re-theme
- `assets/js/header.js` — shared site header, injected into each page via `<script src="assets/js/header.js"></script>`
- `assets/js/footer.js` — shared site footer, injected into each page via `<script src="assets/js/footer.js"></script>`
- `assets/img/` — figures; `assets/cv.pdf` for the downloadable CV
- `CNAME` — custom domain (one line, bare hostname)
- `.nojekyll` — tells Pages not to run Jekyll
