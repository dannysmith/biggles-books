# Biggles Book Collection

A simple static site tracking my collection of W.E. Johns' Biggles books. Published at [biggles.danny.is](https://biggles.danny.is).

## Structure

- `canonical.json` — All 98 Biggles books with chronology, period, and publication date
- `collection.json` — My collection: ownership status, copies, edition details
- `index.html` — Static site that loads both JSON files client-side
- `CNAME` — GitHub Pages custom domain config

## How it works

No build step. The site is a single HTML file that fetches the two JSON files and renders everything client-side. Deploy by pushing to GitHub and enabling GitHub Pages.

## Updating

When I acquire a new book:
1. Update the relevant entry in `collection.json`
2. Update the corresponding note in my Obsidian vault (`~/notes/5-documents/Biggles/`)
3. Push to GitHub

## Data model

**canonical.json** uses chronological story order as the ID (1-99, with 37 skipped — that was "Comrades in Arms", a multi-series compilation).

**collection.json** entries reference `book_id` matching canonical IDs. Only books with some relationship (owned, on Kindle, read, wanted) have entries. Books absent from collection.json are not owned in any form.

Key fields in collection entries:
- `owned` — physical copy
- `on_kindle` — Kindle copy
- `want_upgrade` — own it but want a better edition
- `copies[]` — details of physical copies (year, first_edition, paperback, notes)
