# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

A presentation package for the **"Kaffe & ChatGPT"** event at **UNObanegaard**
(kaffebar & vinbar) — a beginner-friendly workshop that teaches ChatGPT from
scratch through live demos.

It contains three deliverables:

- `presentation/` — the slide deck (reveal.js), shown on screen during the event
- `handout/` — a one-page cheat sheet for attendees to take home
- `demos/` — step-by-step scripts for the live ChatGPT demos

## Language

**All attendee-facing content is in Danish.** Slides, handout text, demo prompts,
speaker notes — write and edit them in Danish, in a warm, welcoming, plain-spoken
tone aimed at non-technical beginners. Avoid jargon; when a technical term is
unavoidable, explain it simply. (Code, comments, and commit messages may be in
English.)

## Structure & conventions

- **`presentation/index.html`** — the entire deck is one HTML file. Each slide is
  a `<section>`. Slides are separated by large banner comments
  (`SLIDE 01 · TITELSIDE`, etc.) — keep that numbering scheme when adding slides,
  and renumber the comments if you insert one in the middle.
- **Speaker notes** live in `<aside class="notes">` inside each section (shown via
  reveal.js speaker view, key `S`).
- **`presentation/style.css`** — all custom styling. The UNObanegaard look (warm
  browns/beige, the `UNO`+`banegaard` wordmark) is defined here; reuse existing
  classes rather than adding inline styles where possible.
- **`handout/cheatsheet.html`** and **`demos/prompts.md`** reference specific slide
  numbers (e.g. "Slide 12"). If you reorder or renumber slides, update these
  cross-references so they stay in sync.

## Tech stack

- Plain static HTML/CSS — **no build step, no package manager, no dependencies to
  install.**
- reveal.js 4 is loaded from a CDN (jsDelivr) in `index.html`. There is nothing to
  compile or bundle.

## How to preview

Just open the file in a browser — no server required:

- Presentation: open `presentation/index.html`
- Handout: open `handout/cheatsheet.html`

Reveal.js keys: `F` fullscreen, `S` speaker notes, `Esc` slide overview,
arrow keys to navigate.

## When making changes

- Keep the beginner-friendly Danish tone consistent across slides, handout, and
  demos.
- Preserve the event details (date, time, venue) unless asked to change them.
- After editing slides, sanity-check that slide-number references in the handout
  and demo scripts still line up.
