# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Liberty Power Gardens is a landing page for a community-scale food waste recycling company, built with Jekyll.

## Commands

```bash
bundle install                # Install Ruby dependencies
bundle exec jekyll serve      # Start dev server with live reload at http://localhost:4000
bundle exec jekyll build      # Build static site to _site/
```

## Architecture

- **`_layouts/landing.html`** — Custom standalone landing page layout with embedded CSS (does not use Minima theme styles)
- **`index.html`** — Landing page entry point (uses `layout: landing`)
- **`_layouts/detail.html`** — Shared layout for the unit pages (`units/`) and value-proposition pages (`solutions/`); styles in `assets/css/detail.scss`
- **`_includes/site-nav.html`** — Nav + mobile menu used by every layout; Units/Solutions menu items come from `_data/navigation.yml` (dropdown styles in `assets/css/site-nav.scss`)
- **`_config.yml`** — Site title, description, build settings
- **`assets/images/`** — Logo SVG and image assets
- **`_site/`** — Generated output (gitignored, do not edit)

### Brand Colors
- `#f9e15e` — Flame yellow (accent)
- `#7FB2A5` — Teal green (primary)
- `#a5afa6` — Gray (borders, muted text)

### Content rules for unit and solution pages
- Performance numbers are preliminary **design targets** and must be labeled as such.
- Units are **off-grid**: power and heat are used on-site. Never claim grid export.
- Water is **irrigation-grade as standard**; drinking-quality only with the filtration add-on.
- Keep digester internals generic (patent pending) and don't name equipment vendors.
- Products: **1 × 20'** (~500 lbs/day), **1 × 40'** (~1,000 lbs/day, all-in-one), **2 × 40'** (~1 ton/day; one digestion + one processing container), plus the **Growth Unit** (three 40' containers in a square around 1,600 sq ft of climate-controlled, artificially lit grow space; passive cooling capable).
