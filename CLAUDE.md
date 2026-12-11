# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A Hugo static site, intended as an architecture portfolio ("portfolio-archi"). It is currently a bare `hugo new project` scaffold: all directories (`content/`, `layouts/`, `assets/`, `data/`, `i18n/`, `static/`, `themes/`) are empty, no theme is installed, and `hugo.toml` still holds placeholder values (`baseURL = 'https://example.org/'`, `title = 'My New Hugo Project'`). Without layouts or a theme, `hugo` renders no HTML pages.

Git repo on branch `main`, tracking `origin` = https://github.com/adperraud/portfolio-archi.git over HTTPS on purpose (credentials are handled by Git Credential Manager; no SSH key on this machine, so don't switch the remote to SSH). No Node/npm tooling, Hugo Modules (`go.mod`) or CI config.

## Commands

Hugo v0.171.0 (extended) is installed locally.

- `hugo server -D` starts the dev server with live reload at http://localhost:1313 and includes drafts.
- `hugo` builds to `public/`. Add `--minify` for production and `--gc` to clean unused cache files in `resources/`.
- `hugo new content <section>/<name>.md` creates content from `archetypes/default.md`, which uses TOML front matter (`+++`), starts with `draft = true`, and derives the title from the filename.

There are no tests or linters.

## Conventions

- Configuration is TOML (`hugo.toml`); keep front matter in TOML to match the archetype.
- `public/` and `resources/` are generated output and should not be edited by hand.
- Project-level `layouts/` override any theme's templates with the same path, so put site-specific templates there instead of editing files under `themes/`.
