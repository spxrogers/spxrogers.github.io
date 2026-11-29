# CLAUDE.md

## Project

Personal website for Steven Rogers, hosted on GitHub Pages at spxrogers.com. Built with Jekyll 4.3.

## Tech Stack

- **Framework:** Jekyll 4.3 (Ruby)
- **Styling:** plain CSS (inline in `index.html`, `assets/css/site.css` for other pages)
- **Markdown:** Kramdown with GFM parser, Rouge syntax highlighting
- **Hosting:** GitHub Pages, custom domain via CNAME

## Local Development

Ruby is managed via **rbenv**. A `.ruby-version` file is already set up.

```bash
just install   # bundle install
just build  # jekyll build
just run    # jekyll serve (localhost:4000)
```

## Project Structure

- `_config.yml` — Jekyll config (site URL, theme settings, social links)
- `_layouts/` — HTML layout templates
- `_includes/` — Reusable HTML partials
- `assets/` — CSS
- `static/` — Static pages
- `index.html` — Homepage. Self-contained (`layout: null`): its CSS and JS are inline. Role pills (`?t=<role>` deep links) reveal each section; builder content comes from `_data/projects.yml` and `_data/farewells.yml`.
- `_includes/project-href.html` — Adds UTM params to external project links
- `_layouts/page.html` + `assets/css/site.css` — Shared shell (styles, footer, copy-email) for the 404 page and `/farewell/<slug>/` pages (via `_layouts/farewell.html`). Tokens mirror `index.html`; keep them in sync.

## Conventions

- Site URL: `https://spxrogers.com`
- Permalinks: `pretty` (directory-style URLs)
