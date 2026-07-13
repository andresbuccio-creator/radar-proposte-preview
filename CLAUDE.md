# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## What this is

**Radar Concessioni — proposte di preview** is a static gallery of **design
proposals** for the homepage of a (fictional/in-pitch) product called *Radar
Concessioni*. The product concept: a service that monitors Italian public
tenders for beach concessions ("gare per le concessioni balneari") under the
Bolkestein reform, and alerts operators/investors when a tender opens in their
municipality.

This repo is **not the product**. It is a shareable set of static mockups used
to evaluate two design directions:

1. **Brand identities** (`brand/`) — 20 complete visual identities, each with its
   own logo (inline SVG), palette, typography and hero.
2. **Homepage layouts** (`layout/`) — 20 different homepage structures rendered on
   the current "skin" (dark navy palette).

All content is in **Italian**. All data shown (numbers, tenders, prices, dates)
is **fake/example data** for demonstration only.

## Tech stack

- **Pure static HTML.** No build system, no bundler, no package manager, no
  dependencies, no JavaScript frameworks.
- CSS is written **inline** in a `<style>` block inside each HTML file's `<head>`.
- The only scripting is small vanilla `<script>` snippets inside individual
  layout files where an interaction is demoed (e.g. live list filtering). Most
  pages have none.
- Logos are **inline SVG** — no image assets, no icon libraries. Emoji are used
  as decorative icons.
- Hosted via **GitHub Pages** (`.nojekyll` disables Jekyll processing;
  `robots.txt` + per-page `<meta name="robots" content="noindex,nofollow">` keep
  it out of search indexes since it's a private evaluation page).

There is nothing to install, compile, or run. To preview locally, open the HTML
files in a browser or serve the directory with any static server, e.g.:

```
python3 -m http.server 8000   # then open http://localhost:8000/
```

## Repository structure

```
.
├── index.html          Landing page — two cards linking to the brand and layout galleries
├── robots.txt          Disallow all crawlers
├── .nojekyll           Serve files as-is on GitHub Pages
├── brand/              20 brand-identity proposals + gallery
│   ├── GALLERIA.html            Grid gallery embedding each brand via scaled <iframe>
│   ├── 01_sonar.html … 20_adriatico.html   One file per identity
│   ├── clarity_logo_proposte.html   20 logo variants for the CLARITY identity
│   └── clarity_logo_ombrellone.html Ombrellone × Radar logo explorations (K1–K6)
└── layout/             20 homepage-layout proposals + gallery
    ├── GALLERIA.html            Grid gallery embedding each layout via scaled <iframe>
    └── 01_cerca_first.html … 20_scelta.html   One file per layout
```

### The three galleries

- `index.html` is the entry point: two big cards → `brand/GALLERIA.html` and
  `layout/GALLERIA.html`.
- Each `GALLERIA.html` is a responsive card grid. Each card shows a **live
  preview** by embedding the target page in an `<iframe>` scaled down with
  `transform: scale(...)`, plus a color-swatch strip, a short description, and an
  "Apri a schermo intero →" link (`target="_blank"`).

### Naming convention

Files are numbered `NN_slug.html` (zero-padded, lowercase, underscore-separated),
ordered to match their position in the gallery and their internal label
(e.g. `07_atlante.html` → "IDENTITÀ 7 · ATLANTE"; `10_calendario.html` →
"Proposta 10 — Il calendario delle scadenze"). Keep numbering, filename, gallery
card, and in-page label/`<title>` in sync.

## Conventions each page follows

**Brand pages** (`brand/NN_*.html`) are self-contained and share this skeleton:

- `<html lang="it">`, `<meta name="robots" content="noindex,nofollow">`.
- A `:root` CSS custom-property block defining that identity's palette
  (`--bg`, `--panel`, `--line`, `--txt`, `--muted`, `--accent`, …). **The palette
  is unique per identity** — this is the whole point of the exercise.
- A `<nav>` with the identity's inline-SVG logo, a hero, a features section, and a
  closing **brand panel** (`.brand`) that documents the palette (`.swatches` with
  hex codes), the logo lockups, and a prose note on the vibe/typography.
- A final `.note` line stamping the identity, e.g. `BRAND 1 — SONAR · mockup
  statico…`.

**Layout pages** (`layout/NN_*.html`) share the **current site skin** (dark navy:
`--bg:#0a2540`, `--accent:#38bdf8`, `--gold:#fbbf24`, status colors
`--open/--prep/--closed`) and vary the **page structure** instead of the brand.
Each has a `<nav>`, a hero variant, content sections demonstrating that layout's
idea (search-first, countdown/urgency, full-bleed map, editorial, dual-audience,
live list, Q&A, email alert, stats, calendar, regions, free/pro, per-comune,
investors, daily bulletin, method, cases, how-it-works, mobile, choose), and a
`.note` footer.

**Shared idioms** (worth matching when editing):

- CSS lives inline; classes are terse (`.wrap`, `.btn`, `.btn-primary`,
  `.hero`, `.h2`, `.fc`, `.card`, `.note`, `.mono`). `.wrap` is the
  `max-width` centered container.
- Responsive via a small `@media(max-width:…)` block at the end of the style,
  usually collapsing multi-column grids to one column.
- Buttons: `.btn` + a modifier (`.btn-primary`, `.btn-ghost`, `.btn-gold`,
  `.btn-sm`).
- Recurring domain content: municipalities ("comuni"), regions, tender status
  badges (aperta / in preparazione / chiusa), countdowns, `Radar Pro` upsell,
  "fonti ufficiali" (Gazzetta Ufficiale, albi pretori, portali appalti).

## Working in this repo

- **Match the existing file, don't restructure it.** These are visual artifacts;
  each is a deliberate design. Edit inline styles/markup in place and preserve the
  per-page palette and idioms above.
- **Keep it dependency-free and static.** Do not introduce a build step, npm,
  external CSS/JS/font/CDN links, or image files. Logos stay inline SVG; assets
  stay embedded.
- **Keep the noindex protections.** Every page keeps `robots noindex,nofollow`;
  don't remove `.nojekyll` or loosen `robots.txt`.
- **Content is Italian; data is fake.** Preserve Italian copy and the
  "mockup statico, dati d'esempio" framing. Don't present sample numbers as real.
- **When adding a proposal:** create `brand/NN_slug.html` or `layout/NN_slug.html`
  following the skeleton, then add a matching card to the corresponding
  `GALLERIA.html` (swatch strip + `<iframe>` preview + description + open link),
  and update the counts/lists in `index.html` and the gallery header if they
  reference a total (currently "20").
- **Verify by eye.** There are no tests or linters. After a change, open the
  affected page and its gallery card in a browser to confirm layout, palette, and
  the scaled iframe preview still render correctly.

## Git workflow

- Commit messages in this repo are written in **Italian**, describing what changed
  at the proposal level (see `git log` — e.g. "Identità di marca a 20: aggiunte
  17 MAREA, 18 INCHIOSTRO…"). Match that style.
- Default branch is `main`. Do not open a pull request unless explicitly asked.
