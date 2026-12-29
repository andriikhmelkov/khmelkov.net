# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Single-page personal website for khmelkov.net. Static HTML/CSS/JS with no build step, no package manager, and no tests — the site is `index.html` and `404.html`, plus `css/styles.css`, `js/site.js`, the fonts in `fonts/`, and the images in `img/`.

## Development

Serve the directory (`python3 -m http.server 8000`) and open it in a browser; `404.html` uses root-relative paths, so it only renders correctly when served. The browser caches `js/site.js` and `css/styles.css` aggressively, so hard-reload after editing them.

There is nothing to build. CI validates before deploying (see below); to run the same checks locally: `npx html-validate@11 index.html 404.html` (rules in `.htmlvalidate.json`) and `docker run --rm -v "$PWD":/site:ro -w /site lycheeverse/lychee --offline --include-fragments --root-dir /site index.html 404.html`.

## Deployment

`.github/workflows/pages.yml` deploys to GitHub Pages (source: GitHub Actions, no Jekyll). A `check` job runs first and blocks the deploy on failure: html-validate, an offline lychee pass over local links, `srcset` images, and `#anchors`, and a check that every `url()` in `styles.css` exists. External links are deliberately not checked. The build job then copies the repo root minus dotfiles and `CLAUDE.md` into the Pages artifact. `CNAME` pins the custom domain `khmelkov.net`. Pushing to `main` deploys — there is no staging environment, so verify rendering locally first.

## Architecture

`index.html` holds all content in commented section blocks (`<!-- Header -->`, `<!-- Hero -->`, `<!-- Career -->`, `<!-- Principles -->`, `<!-- Away from work -->`, `<!-- Contact -->`). Sections are anchored by `id` (`#career`, `#principles`, `#away`, `#contact`) and linked from the header nav — adding a section means adding both the block and its nav entry.

No CSS framework. `css/styles.css` is the whole design system: `@font-face` rules, color and type tokens on `:root` (with a `prefers-color-scheme: dark` override), then layout and components. Fonts are self-hosted variable WOFF2 files in `fonts/`, split into latin and latin-ext subsets: Archivo for headings/UI, Source Serif 4 for reading text. The page makes no third-party requests.

The career section is a geological cross-section: `.strata` list items are ordered surface (current role) to bedrock (first role), each colored by `--layer-N` tokens with a jagged top edge from `clip-path`. A scroll-driven animation (`animation-timeline`, behind `@supports` and reduced-motion checks) settles the layers together.

The "Away from work" section contains `.reel`, a full-bleed photo strip. Its base styles are a swipeable, snapping row of square photos. Inside `@supports (animation-timeline: view())` and a reduced-motion guard, it becomes a sticky stage where the twenty-one `.reel-item` cards are absolutely positioned and dealt from one pile to the other: each card has its own `animation-range` slice of the section's `--reel` view timeline, and per-card `--rot-*`/`--z-*` custom properties feed the shared `deal` keyframes. Piles sit left/right, or top/bottom under 700px. Adding or removing a photo means adding or removing an `:nth-child` rule with its range slice.

`js/site.js` adds optional extras on top of a page that works without it:
- Species hunt: `.critter` buttons hidden around the page (`data-species`, `data-name`, `data-note`); progress persists in `localStorage` and shows in the `#field-log` panel. Adding or removing a critter updates the count, the field log, and the `[data-hunt-hint]` sentence automatically; saved species no longer on the page are ignored.
- Core samples: clicking a `.stratum` toggles its hidden `.core-sample` line. It is a mouse-only easter egg by choice. To hint at it, a tremor runs down the layers the first time they scroll into view (until the visitor has taken a sample, tracked as `core-sampled` in `localStorage`), and a layer lifts slightly on hover.
- Terminal: `~` or `` ` `` (or `[data-open-terminal]`) opens the `#terminal` dialog; commands live in the `commands` object. Its `cat` files, `whoami`, and LinkedIn link are read from the page at load, so page edits carry over; keep the selectors they use (`.stratum`, `.principle`, `.pursuits h3`, `.hero-lead`, the LinkedIn link in `.contact`) in step with the markup.
- Antarctica mode: Konami code or the terminal's `snow` command toggles falling snow and a waddling penguin.

## Content rules

Career facts must come from the user. The public timeline starts at system administrator. Easter egg copy can joke, but must not invent facts about the user's life.

The hero portrait (`img/andrii-{600,1000,1200}.*`) is a 4:5 crop of a photo by Vitalie Odobescu. When re-exporting it, keep the photographer's copyright in the file metadata.

## Known loose ends

- The `img/reel-*.webp` photos carry descriptive alt text rather than place names, because the locations were never confirmed.
