# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal academic website for Don Rolih (PhD in physics, University of Ljubljana, defended Dec 2026; formerly Young Researcher at the Jožef Stefan Institute), served via GitHub Pages at donrolih.com from `main`. It is a Jekyll site based on the "Researcher" theme by Ankit Sultana (a fork, not a `remote_theme`). `README.md` is the public repo description on GitHub; keep it in sync when the workflow changes, and keep the theme's GPL credit in it.

`_config.yml` has an `exclude:` list (CLAUDE.md, README.md, LICENSE, `_cv`, Gemfiles) so repo-only files aren't served on the site. Add new repo-only files there. Because a custom `exclude` can replace Jekyll's defaults, keep the Gemfile entries.

## Commands

```sh
bundle install                 # install github-pages gem set (matches GitHub Pages' Jekyll version)
bundle exec jekyll serve       # local dev server at http://localhost:4000 with auto-rebuild
bundle exec jekyll serve --drafts   # also render posts in _drafts/
bundle exec jekyll build       # build into _site/
```

There are no tests or linters. `_site/` is build output (git-ignored) — never edit it.

## Structure

- `_config.yml` — site title, nav bar entries (`nav:`), and social IDs (`github_username`, `orcid_id`, `google_scholar_id`, `email`) that the layout turns into header icons/links. Changes here require restarting `jekyll serve`.
- `_layouts/default.html` — the single page shell: navbar, social SVG icons, footer, and KaTeX auto-render (`$...$` inline, `$$...$$` display math works in any page/post). The nav entry named exactly `"Resume"` opens in a new tab.
- `_layouts/post.html` — wraps `default`; renders title and date for blog posts.
- `_sass/` + `css/main.scss` — styles; `main.scss` just imports `_style.scss`. Accent color lives in `_sass/vars.scss`.
- Pages: `index.md` (About, at `/`), `blog.md` (lists `site.posts`), `publications/index.md`.
- Blog posts go in `_posts/YYYY-MM-DD-slug.md` with `layout: post` and a `title`; drafts in `_drafts/`. `_org/` is ignored by Jekyll (underscore prefix) and appears to be for source notes.

## Publications page conventions

`publications/index.md` is hand-written Markdown grouped by year (newest first). The year and order are by **first arXiv submission date**, not journal publication date.

Papers are numbered globally, newest = highest, as one reversed ordered list per year heading. The theme draws `[n]` labels with a CSS counter (`_sass/typography.scss`), so each year's list ends with an IAL like `{: reversed="reversed" style="counter-reset: list N"}` where N = (highest number in that list) + 1. Adding a paper means bumping N on every list above and including the year it lands in. Each entry: bold title, author list, a `·`-separated link line (journal/arXiv · PDF · Supporting Data (Zenodo)), then an italicized one-paragraph abstract. Local PDFs are stored at `publications/assets/papers/<year>/<YYYY-MM-DD>-<slug>/<firstauthor><year>_<slug>_<venue>.pdf`; theses under `publications/assets/theses/`.

## Assets

- `profile.jpg` — About-page photo. Strip EXIF/GPS metadata from any photo before adding it (iPhone photos carry location).
- `resume.pdf` — built from `_cv/cv.tex` (moderncv, bundled class files; `_cv/` is not published by Jekyll). Rebuild with `cd _cv && latexmk -pdf cv.tex && cp cv.pdf ../resume.pdf`. It began as a copy of the Humboldt application CV (iCloud `FundingApplications/2026-09-humboldt-fellowship/humboldt-cv/`) but is now maintained separately here — don't copy over it from there.

## Known loose ends

- `index.md` still has placeholder Lorem ipsum text and empty sections.
