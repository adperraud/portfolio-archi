# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A Hugo static site, intended as an architecture portfolio ("portfolio-archi"). Early stage: `content/`, `layouts/`, `assets/`, `data/`, `i18n/` and `static/` are still empty, and `hugo.toml` still holds placeholder values (`baseURL = 'https://example.org/'`, `title = 'My New Hugo Project'`).

The theme is **Ananke** (`github.com/gohugo-ananke/ananke/v2`), imported as a **Hugo Module** via `[[module.imports]]` in `hugo.toml` and pinned in `go.mod`/`go.sum` (module path `github.com/adperraud/portfolio-archi`). It is not in `themes/` (that folder is empty); Hugo downloads it into its module cache. This requires Go on the PATH (Go 1.27 is installed). To customize the theme, copy the template from Ananke into the same path under project `layouts/` rather than editing the module cache.

Git repo on branch `main`, tracking `origin` = https://github.com/adperraud/portfolio-archi.git over HTTPS on purpose (credentials are handled by Git Credential Manager; no SSH key on this machine, so don't switch the remote to SSH). No Node/npm tooling or CI config.

## Commands

Hugo v0.171.0 (extended) is installed locally.

- `hugo server -D` starts the dev server with live reload at http://localhost:1313 and includes drafts.
- `hugo` builds to `public/`. Add `--minify` for production and `--gc` to clean unused cache files in `resources/`.
- `hugo new content <section>/<name>.md` creates content from `archetypes/default.md`, which uses TOML front matter (`+++`), starts with `draft = true`, and derives the title from the filename.
- `hugo mod get -u` updates Ananke to its latest version; `hugo mod tidy` cleans `go.mod`/`go.sum`. Commit both files after either.

There are no tests or linters.

## Conventions

- Configuration is TOML (`hugo.toml`); keep front matter in TOML to match the archetype.
- `public/` and `resources/` are generated output and should not be edited by hand.
- Project-level `layouts/` override the theme's templates with the same path, so put site-specific templates there.
