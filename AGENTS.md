# AGENTS.md

Personal portfolio of Luis García Subirachs (Technical Project Manager | Software Engineering | AI-Assisted Development). Static site published with GitHub Pages at https://lgarcias.github.io/.

## Stack and constraints

- HTML5, CSS3 and vanilla JavaScript (ES6+). No frameworks, no build step, no backend, no package manager.
- Site language: English. Chat with the owner in Spanish.
- All asset paths are relative so the site works from a subpath. No `localhost` references.
- No third-party requests: fonts are self-hosted in `assets/fonts/` (Latin subset, SIL OFL). Do not add Google Fonts, CDNs or analytics (the owner is in Germany; GDPR).
- Accessibility is required: semantic HTML, keyboard support, visible focus, `prefers-reduced-motion`.

## Layout

```
index.html          Single page: hero, profile, experience, projects, expertise, education, contact
talos.html          TALOS case study (header and footer duplicated from index.html)
css/base.css        Layout and components, driven by CSS custom properties
css/theme.css       "Blueprint" look: navy + cyan, grid background, rail timeline. Variables live in :root
css/fonts.css       @font-face rules
js/main.js          Mobile nav, current-section highlight, reveal-on-scroll
assets/documents/   Downloadable CV
```

Design system: Bricolage Grotesque (headings), IBM Plex Sans (body), IBM Plex Mono (labels). Accent `#3dd6f5` on `#0a1020`. No skill bars or percentages, no stock photos, no glassmorphism.

## Branches and publishing

- Work on `dev`. `main` is the production branch that GitHub Pages serves.
- Publish with a PR `dev` → `main`.
- **Do not push, merge or publish without the owner's explicit approval.** Commit only when asked.

## Content rules (do not break)

The owner's CV is the source of truth. Never invent employment, dates, metrics, links or skills.

- Distinguish employment, formal training and independent projects. AI experience comes from the AI4Devs Master (LIDR, 2026) and personal projects since 2024; do not overstate it.
- UPC is "first year completed", not a degree.
- Language levels: no CEFR levels except German B1, which the CV states.
- The CV does not explain 2013–2017 or the period after Dec 2023. Leave the gaps unexplained.
- **Privacy: never publish the phone number.** The published CV (`assets/documents/Luis-Garcia-Subirachs-CV.pdf`) is a copy of the CV v4 with the phone number redacted. When replacing it, redact the phone again and check the text no longer contains it.
- Email, LinkedIn (`linkedin.com/in/luisgarciasubirachs`) and GitHub (`github.com/lgarcias`) are the public contacts.
- Owner is open to work: the hero shows "Open to opportunities".

### Projects

| Project | Repo | Visibility | On the site |
|---|---|---|---|
| TALOS | `lgarcias/talos` | **Private** | Own page `talos.html`, no code link, "walkthrough on request" |
| VoxToDoc (the CV's "Whisper Transcription Platform") | `lgarcias/VoxToDoc` | **Private** | Card, no link |
| Algorithmic Trading Bot | `lgarcias/trading-bot` | Public | Card with GitHub link |

TALOS is a research and engineering project. Never describe it as a commercial product or as a proven profitable trading system. Facts about it come from the CV and the TALOS repo docs (`README.md`, `docs/TALOS.md`); check them before adding claims.

## Verification

Preview locally:

```bash
python3 -m http.server 8000   # http://localhost:8000
```

Before calling a change done, check in a browser at 1440, 1280, 768 and 390 px: no horizontal overflow, clean console, working menu, working CV download and anchor links. Run the browser from this repo only for checks; screenshots go to `.playwright-mcp/`, which is git-ignored.

Gotchas:
- The reveal animation hides sections until they are scrolled into view; scroll the page before taking full-page screenshots.
- The anchor `#top` is on `<body>`, not on the sticky header.
- `.job`, `.project`, `.stages li`, `.skills section` and `.highlight` get the `reveal` class from JS; style the visible state with `.reveal.is-in`.

## Open items

- No Open Graph preview image (`og:image`) yet.
