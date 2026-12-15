# Liberty Power Gardens

Community-scale food waste recycling that diverts waste from landfills, reduces greenhouse gas emissions, and returns renewable energy and resources to the neighborhoods we serve.

## About

Liberty Power Gardens is building neighborhood-scale biodigestion systems that transform food waste into clean energy, fertile soil, and potable water. Unlike centralized waste processing, our sites become community gardens that pump renewable resources back into the local ecosystems they serve.

**Key impact areas:**
- Divert food waste from landfills (Jersey City alone generated ~40,000 tons in 2021)
- Reduce greenhouse gas emissions by capturing methane (20x more potent than CO₂)
- Lower residents' utility bills through locally generated electricity and heat
- Promote energy independence with distributed, community-owned infrastructure

## Tech Stack

- **Static site generator:** [Jekyll](https://jekyllrb.com/) 4.4.1
- **Theme base:** [Minima](https://github.com/jekyll/minima) ~2.5 (custom layouts override theme defaults)
- **Typography:** DM Serif Display (headings) + DM Sans (body) via Google Fonts
- **Hosting:** Static HTML — compatible with GitHub Pages, Netlify, or any static host
- **No build tools** beyond Ruby/Bundler — all CSS is inline within layouts

## Getting Started

### Prerequisites

- Ruby (~4.4.1)
- Bundler

### Setup

```bash
git clone <repo-url>
cd liberty-power-gardens
bundle install
```

### Development

```bash
bundle exec jekyll serve
```

Visit [http://localhost:4000](http://localhost:4000). The server watches for file changes and auto-regenerates (except `_config.yml` — restart the server after editing that file).

### Build

```bash
bundle exec jekyll build
```

Output goes to `_site/` (gitignored).

## Project Structure

```
├── index.html                 # Landing page (uses layout: landing)
├── blog.html                  # Blog listing page (uses layout: blog)
├── 404.html                   # Error page
├── units/                     # One page per unit configuration (layout: detail)
│   ├── 20ft.html              #   /units/20ft/   — 1 × 20' Garden
│   ├── 40ft.html              #   /units/40ft/   — 1 × 40' Garden
│   ├── 2x40ft.html            #   /units/2x40ft/ — 2 × 40' Garden
│   └── growth.html            #   /units/growth/ — Growth Unit (3 × 40' around a grow space)
├── solutions/                 # One page per value proposition (layout: detail)
│   ├── waste-diversion.html
│   ├── distributed-power.html
│   ├── food-security.html
│   └── water-security.html
├── _config.yml                # Jekyll site configuration
├── _data/
│   └── navigation.yml         # Units + Solutions menus and cross-link cards
├── _includes/
│   ├── site-nav.html          # Shared nav + mobile menu (every layout)
│   └── art-*.html             # Inline SVG unit illustrations
├── _layouts/
│   ├── landing.html           # Main landing page with all sections
│   ├── detail.html            # Unit + solution pages
│   ├── blog.html              # Blog archive/listing page
│   └── post.html              # Individual blog post template
├── _posts/                    # Blog posts (Markdown with YAML frontmatter)
├── assets/
│   ├── css/
│   │   ├── site-nav.scss      # Nav dropdown + mobile sub-menu styles
│   │   └── detail.scss        # Styles for layout: detail
│   └── images/
│       ├── lpg-logo.svg       # Torch logo
│       └── *.mp4              # Hero background video
├── Gemfile                    # Ruby dependencies
└── CLAUDE.md                  # Claude Code guidance
```

## Unit and Solution Pages

Each page is an HTML file with front matter driving the hero (`eyebrow`, `headline`, `lede`, `hero_art` or `hero_icon`), the key-figure tiles (`figures`, `figures_note`), the closing call to action (`cta_heading`, `cta_text`), and a reading list (`related_posts`, a list of blog post slugs — future-dated posts appear once published). The body is the page's own sections. Cross-links and the nav menus come from `_data/navigation.yml`; add a page there to list it everywhere.

Content rules for these pages:

- Products: **1 × 20'** (~500 lbs/day), **1 × 40'** (~1,000 lbs/day), **2 × 40'** (~1 ton/day), plus the **Growth Unit** (three 40' containers in a square around 1,600 sq ft of climate-controlled, artificially lit grow space; passive cooling capable).
- Performance numbers are **preliminary design targets** and must be labeled that way.
- Units are **off-grid**: energy is used on-site; never claim grid export.
- Water is **irrigation-grade as standard**; drinking-quality only with the filtration add-on.
- Keep digester internals generic (patent pending) and don't name equipment vendors.

## Landing Page Sections

The landing page (`_layouts/landing.html`) is a single self-contained file with embedded CSS and includes:

1. **Fixed nav** (`_includes/site-nav.html`) with logo, section jump links, Units/Solutions dropdowns, and mobile hamburger menu
2. **Hero** with looping video background, animated gradient overlays, and brand name
3. **Impact stats** — 4-column dark section with key metrics
4. **How It Works** — animated SVG process flow diagram (food waste → energy/soil/water) with flowing particle effects
5. **What We Deliver** — value proposition cards linking to the solution pages
6. **Choose Your Configuration** — cards linking to the unit pages
7. **Our Approach** — differentiator section
8. **Blog preview** — 3 most recent posts pulled dynamically via Liquid
9. **Contact form** — name, email, subject, message
10. **Footer**

## Blog

Posts live in `_posts/` using standard Jekyll naming: `YYYY-MM-DD-title.markdown`. The blog index at `/blog/` lists all posts with category tags, dates, and excerpts.

To add a new post:

```bash
touch _posts/2026-04-04-your-post-title.markdown
```

Front matter template:

```yaml
---
layout: post
title: "Your Post Title"
date: 2026-04-04
categories: sustainability
---

Your content here...
```

## Brand

### Colors

| Color | Hex | Usage |
|-------|-----|-------|
| Flame yellow | `#f9e15e` | Accents, output highlights, brand name |
| Teal green | `#7FB2A5` | Primary, nav links, process nodes, card borders |
| Gray | `#a5afa6` | Muted text, borders, connectors |
| Dark | `#1a1a1a` | Dark sections, text |

### Typography

- **Headings:** DM Serif Display (serif, weight 400)
- **Body:** DM Sans (sans-serif, weights 400–700)

Both loaded via Google Fonts.

### Logo

The torch logo (`assets/images/lpg-logo.svg`) uses the brand color palette — flame yellow for the torch flame, teal for the base, gray for the border.

## Responsive Design

- **Desktop:** Full layout with horizontal nav links, 4-column stats, 2-column cards
- **Tablet (≤768px):** Hamburger menu slide-out, 2-column stats, single-column cards
- **Mobile (≤480px):** Stacked stats, compact spacing

## License

All rights reserved. Copyright Liberty Power Gardens.
