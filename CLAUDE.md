# CLAUDE.md

## Project

Personal website for Steven Rogers, hosted on GitHub Pages at spxrogers.com. Built with Jekyll 4.3.

## Tech Stack

- **Framework:** Jekyll 4.3 (Ruby)
- **Styling:** Sass (compressed), Harmony theme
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
- `assets/` — CSS/Sass, images, fonts
- `static/` — Static pages
- `index.html` — Homepage. Self-contained (`layout: null`): its CSS and JS are inline. Role pills (`?t=<role>` deep links) reveal each section; builder content comes from `_data/projects.yml` and `_data/farewells.yml`.
- `_includes/project-href.html` — Adds UTM params to external project links
- `_layouts/landing.html` + `assets/css/landing.scss` — Used by the 404 page and `/farewell/<slug>/` pages

## Conventions

- Site URL: `https://spxrogers.com`
- Permalinks: `pretty` (directory-style URLs)
- Sass lives in `assets/css/_sass/`, compiled with compressed style
