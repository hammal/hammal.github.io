# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal academic website for Hampus Malmberg, built with [Jekyll](https://jekyllrb.com) and the [al-folio](https://github.com/alshedivat/al-folio) theme. Deployed to GitHub Pages at [hammal.github.io](https://hammal.github.io).

## Commands

**Local development:**
```bash
bundle install          # Install Ruby gems
bundle exec jekyll serve  # Serve at http://localhost:4000
```

**Production build (matches CI):**
```bash
export JEKYLL_ENV=production
bundle exec jekyll build
```

**Formatting (Prettier + Liquid plugin):**
```bash
npm install             # Install prettier and @shopify/prettier-plugin-liquid
npx prettier . --check  # Check formatting (run before committing)
npx prettier . --write  # Auto-fix formatting
```

## CI/CD Pipelines

- **deploy.yml** — Builds and deploys to GitHub Pages on push to `master`
- **prettier.yml** — Checks formatting on all PRs and pushes; failing PRs get a diff comment
- **broken-links.yml** — Lychee link checker on PRs and pushes (excludes template docs)

## Content Architecture

Personal content lives in these directories (never overwritten during upstream al-folio template updates):

| Path | Purpose |
|------|---------|
| `_pages/about.md` | Homepage with bio, news, and selected papers |
| `_pages/publications.md` | Auto-rendered from BibTeX via jekyll-scholar |
| `_pages/cv.md` | CV rendered from `_data/cv.yml` |
| `_pages/talks.md` | Talks rendered from `_data/talks.yml` |
| `_bibliography/papers.bib` | All publications in BibTeX format |
| `_data/coauthors.yml` | Last name → profile URL mapping for auto-linking |
| `_data/cv.yml` | Full CV structured data |
| `_data/supervision.yml` | Student supervision records |
| `_data/talks.yml` | Talks and presentations |
| `_news/` | Individual news items (Markdown files) |
| `_projects/` | Research project pages |
| `assets/img/` | Images (auto-converted to WebP by jekyll-imagemagick) |

Template infrastructure (`_includes/`, `_layouts/`, `_sass/`, `_plugins/`, `assets/js/`, `assets/css/`) is maintained by tracking upstream al-folio.

## Publications System (jekyll-scholar)

Publications are driven by `_bibliography/papers.bib`. Key BibTeX fields beyond standard ones:

- `selected={true}` — Shows paper in the "selected publications" section on the homepage
- `abbr={TCAS-I}` — Venue abbreviation badge
- `arxiv={2410.16828}` — Links to arXiv preprint
- `abstract={...}` — Shown in expandable section
- `pdf`, `code`, `poster`, `slides`, `website` — Additional link buttons

The `scholar:` section in `_config.yml` controls author highlighting (`last_name: [Malmberg]`), citation style (IEEE), grouping by year descending, and `bibtex_filters`.

Author names in BibTeX are auto-linked to profile pages via `_data/coauthors.yml` (keyed by last name, supporting multiple first name variants).

## Key Configuration (`_config.yml`)

Site-wide settings are in `_config.yml`. Sections of note:
- `scholar:` — Publication rendering settings
- `enable_publication_badges:` — Altmetric, Dimensions, Google Scholar badges
- `filtered_bibtex_keywords:` — Fields stripped from the displayed BibTeX
- `imagemagick:` — WebP responsive image generation (requires ImageMagick installed)
- `enable_math: true` — MathJax enabled site-wide

## Upstream Template Sync

To pull upstream al-folio improvements while preserving personal content:

```bash
git remote add upstream https://github.com/alshedivat/al-folio.git
git fetch upstream
git checkout upstream/master -- _includes/ _layouts/ _sass/ _plugins/
git checkout upstream/master -- assets/js/ assets/css/ assets/fonts/ assets/webfonts/
git checkout upstream/master -- Gemfile bin/ package.json requirements.txt
# Manually merge _config.yml — do NOT take it wholesale from upstream
```
