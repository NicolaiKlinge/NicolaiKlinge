# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

Materials for a "Kaffe & ChatGPT" beginner workshop held at UNObanegaard (a Danish kaffebar & vinbar). There is no application code, build system, package manager, tests, or linter — just three static deliverables:

- `presentation/index.html` — a 31-slide Reveal.js 4 presentation (reveal.js loaded from the jsdelivr CDN), styled by `presentation/style.css`
- `demos/prompts.md` — the speaker's live-demo scripts: exact prompts to type, timing per demo, a fallback plan ("Nødplan") and a pre-talk checklist
- `handout/cheatsheet.html` — a self-contained, print-ready A4 one-pager ("snydearket") with all CSS inlined

**All audience-facing content is in Danish** (`lang="da"`). Keep it that way; speaker notes and demo scripts are also in Danish.

## Previewing and exporting

No build step. To preview locally:

```bash
python3 -m http.server 8000   # from the repo root
# presentation: http://localhost:8000/presentation/
# handout:      http://localhost:8000/handout/cheatsheet.html
```

The presentation needs internet access to load reveal.js from the CDN. Useful presentation shortcuts (configured in the inline script at the bottom of `index.html`): `S` toggles pause, `N` opens the `?print-pdf` view. PDF export = open with `?print-pdf` appended and print from the browser.

The cheatsheet is sized for A4 portrait (`@page size: A4`, `print-color-adjust: exact`) and must fit a **single** A4 page — check the print preview after any content change.

## Architecture and conventions

### The three files describe one event and must stay in sync

Content is deliberately duplicated across the deliverables. When editing one, propagate to the others:

- **The golden formula** (Rolle + Kontekst + Opgave + Format) appears on slide 11, in the cheatsheet's top row, and implicitly in every demo prompt.
- **Live demos**: slides marked `🔴 Live demo #N` (slides 07, 12, 14, 16, 20, 24) correspond 1:1 to `Demo N` sections in `demos/prompts.md`, which reference their slide numbers. Renumbering or adding a demo means updating both files.
- **The three "Din tur" challenges** (slide 28) are repeated in the cheatsheet's "Prøv det selv" row.
- **The five closing tips** (slide 29) are repeated in the cheatsheet's "Fem råd" row.
- Event metadata (date, time, venue) appears on the title slide, the outro slide, the cheatsheet header/footer, and the top of `demos/prompts.md`.

### Presentation structure (`presentation/index.html`)

- Each slide is a `<section>` preceded by a banner comment: `SLIDE NN · TITLE`. Keep these comments accurate when inserting or reordering slides.
- Every slide has speaker notes in `<aside class="notes">` — new slides should too.
- Demo slides use `class="demo-bg"` (navy background) with `style="padding:60px 80px;"` and a `.demo-marker` badge; content slides start with a `.section-tag` label and an `<h2>`.
- Reveal is initialized at 1280×720 with `center: false`; slides are laid out top-left with fixed padding, so oversized content overflows rather than shrinking.
- Layout is built from reusable classes in `style.css` (`card-grid-2/3/4`, `two-col`, `icon-list`, `prompt-compare`, `quote-box`, `tag-row`, etc.) — prefer these over new one-off CSS.

### Brand theme

Brand colors are CSS custom properties defined at the top of `presentation/style.css` (`--uno-navy: #2D4A6B`, `--uno-cream: #F5F2EE`, `--good-green`, `--bad-red`, etc.). The cheatsheet redeclares a smaller copy of the same palette in its inline `<style>` (`--navy`, `--cream`, …) — if brand colors change, update both files. Typography is Helvetica Neue with uppercase, letter-spaced headings.

### Prompt-comparison pattern

Bad vs. good prompt examples use the paired `.prompt-box` + `.prompt-bad` / `.prompt-good` classes (red/green left borders) in both the presentation and the cheatsheet. Reuse this pattern for any new prompt examples.
