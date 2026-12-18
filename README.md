# Luis García Subirachs — Portfolio

Static personal portfolio (HTML5, CSS3, vanilla JS). No build step, no backend, no third-party requests (fonts are self-hosted).

## Structure

```
index.html            Single-page portfolio
talos.html            TALOS case study page
css/base.css          Layout and components (driven by CSS custom properties)
css/theme.css         "Blueprint" look: navy + cyan, schematic grid, rail timeline
css/fonts.css         Self-hosted @font-face rules
js/main.js            Mobile nav, scroll highlight, reveal animation
assets/documents/     Downloadable CV (PDF, phone number removed)
assets/fonts/         woff2 files (Bricolage Grotesque, IBM Plex; SIL Open Font License)
```

Colours and fonts are CSS custom properties at the top of `css/theme.css`.

## Run locally

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## Deploy (GitHub Pages)

Work happens on `dev`; `main` is what GitHub Pages publishes (Settings → Pages → Deploy from branch → `main`, `/ (root)`).

1. Commit and push to `dev`, and review locally.
2. Open a pull request `dev` → `main` and merge it.
3. The site updates at https://lgarcias.github.io/ in about a minute.

All paths are relative, so the site also works from a repository subpath.

## Maintenance notes

- Content changes: edit `index.html` / `talos.html`.
- Updating the CV: replace `assets/documents/Luis-Garcia-Subirachs-CV.pdf`. Keep the phone number out of the public file.
- Not yet set: an Open Graph preview image (`og:image`).
