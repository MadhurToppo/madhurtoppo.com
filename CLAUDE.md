# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Personal website and blog (https://madhurtoppo.com/), built with Hugo and the PaperMod theme. There are no tests, linters, CI workflows or package manager.

## Commands

```bash
# The theme is gitignored and is not a submodule, so a fresh clone needs it before anything will build
git clone --depth 1 https://github.com/adityatelange/hugo-PaperMod themes/hugo-PaperMod

hugo server -D                      # local preview, including drafts
hugo                                # production build into public/
hugo --destination <dir outside repo>   # check that the site builds without touching public/
```

## Generated output is committed

- `public/` is tracked in git, and commits that change content include the rebuilt `public/` files alongside the source. Never edit `public/` by hand; change the source and run `hugo`.
- `hugo` does not delete outputs that are no longer generated. After removing or renaming a post, tag, category or image, delete the leftover files from `public/`, including old fingerprinted files in `public/assets/`.
- The theme version is not pinned, and the committed output came from a different Hugo version (see the `generator` meta tag in `public/index.html`) than may be installed locally. A rebuild with other versions changes nearly every file in `public/`, so expect a large diff even for a small content change.
- The top-level `assets/` (fingerprinted CSS/JS) and `categories/` directories are leftovers from an earlier build committed at the repo root, not source files.

## Content

- Posts live in `content/posts/<topic>/<slug>.md`, and the path determines the URL (`/posts/<topic>/<slug>/`). Tags and categories come only from front matter, not from the directory.
- Front matter is YAML. Existing posts set `title`, `date`, `draft`, `tags`, `categories` and usually a `cover` block.
- Cover images go in `static/images/` and are referenced from the site root with `relative: false`:

  ```yaml
  cover:
    image: "/images/<file>"
    alt: "..."
    caption: "..."
    relative: false
    hidden: false
  ```

- `content/search.md` (`layout: "search"`) and the home `JSON` output in `hugo.toml` work together: the search page reads the generated `index.json`. Removing either breaks search.

## Configuration

- All site config is in `hugo.toml`. The home page is PaperMod's profile mode, so its text, image and buttons come from `[params.profileMode]`, not from a content file.
- To customise the theme, add overrides under the root `layouts/` (currently empty) or `assets/css/extended/`. Edits inside `themes/` are not tracked and will be lost.
- In TOML, keys belong to the most recent table header. Site-wide params (`ShowReadingTime`, `defaultTheme`, etc.) must go directly under `[params]`, before any `[params.*]` sub-table; below one, Hugo silently nests them there and they have no effect. Check the result with `hugo config`.
