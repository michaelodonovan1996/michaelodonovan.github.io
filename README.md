# Academic website

Static site, plain HTML + CSS, no build step, served by GitHub Pages.

## Structure

- `index.html` — about
- `research.html` — research overview
- `publications.html` — publication list
- `cv.html` — full CV (prints cleanly to PDF via Ctrl-P → Save as PDF)
- `404.html` — custom not-found page (styles inlined on purpose)
- `assets/css/styles.css` — the single stylesheet; edit `:root` to re-theme
- `assets/img/` — figures; `assets/cv.pdf` for the downloadable CV
- `CNAME` — custom domain (one line, bare hostname)
- `.nojekyll` — tells Pages not to run Jekyll

All internal links are relative, so the site works both at
`https://USERNAME.github.io` and at `https://USERNAME.github.io/REPO/`.

## Editing

Sweep these placeholders with find-and-replace across all HTML files:
`Your Name`, `your-handle`, `you@example.org`, `0000-0000-0000-0000`,
`Institution`, `2025-01-01`.

The `<header class="site-header">` block is identical in every page —
edit it in one file and paste it over the others.

CV entries use a single repeating pattern: `<div class="entry">`.
Copy, paste, change four strings.

## Preview locally

    python3 -m http.server 8000
    # open http://localhost:8000

## Deploy

1. Create a repo named `USERNAME.github.io` (user site) or anything else (project site).
   On a Free plan the repo must be public for Pages to work.
2. Push these files to `main`.
3. Settings → Pages → Source:
   - **Deploy from a branch** → `main`, folder `/` (recommended: honours the `CNAME` file)
   - **GitHub Actions** → works, but the `CNAME` file is ignored; set the domain in Settings only
4. Custom domain: Settings → Pages → Custom domain → `example.com`.
   The `CNAME` file must contain the same value, or neither works.
5. DNS at Namecheap (Advanced DNS), after switching nameservers to Namecheap BasicDNS
   and deleting the parking records including the `CNAME *` wildcard:

   | Type  | Host | Value             |
   |-------|------|-------------------|
   | A     | @    | 185.199.108.153   |
   | A     | @    | 185.199.109.153   |
   | A     | @    | 185.199.110.153   |
   | A     | @    | 185.199.111.153   |
   | CNAME | www  | USERNAME.github.io |

6. Once the DNS check passes, tick **Enforce HTTPS**.

## Verifying

    dig @dns1.registrar-servers.com example.com A +short
    curl -sI -H 'Host: example.com' http://185.199.108.153 | head -5

The second command bypasses DNS entirely — if it returns your site, the DNS
records are the only problem; if it returns GitHub's 404, the repo side is.