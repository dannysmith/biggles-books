# Biggles Book Collection

Static site tracking Danny's Biggles book collection, published via GitHub Pages at biggles.danny.is.

## Architecture

No build step. `index.html` loads `canonical.json` and `collection.json` client-side. Deployment is just `git push` with GitHub Pages enabled on the repo.

## Data files

- **canonical.json** — The complete list of 98 Biggles books. IDs are chronological story order (not publication order). ID 37 is intentionally skipped (was "Comrades in Arms", a multi-series compilation). This file rarely changes.
- **collection.json** — Danny's collection status. Only books he has a relationship with (owned, read, on Kindle, wanted, etc.) appear here. Books not in this file = no relationship at all (not owned, not read).

## Keeping in sync

The same data exists in Danny's Obsidian vault at `~/notes/5-documents/Biggles/` (one markdown file per book with frontmatter). When updating collection data, both this repo and the Obsidian files should be kept in sync.

## Key conventions

- Physical copies are listed in `copies[]` with year, first_edition flag, paperback flag, and optional notes
- `want_upgrade` + `upgrade_notes` is for books Danny owns but wants a better edition of (e.g., has a 1980s paperback, wants an older hardback)
- `wanted` is for books not physically owned that Danny is actively looking for
- The site has four views: Looking For, Want Upgrade, Full Collection, First Editions
