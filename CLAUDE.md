# CLAUDE.md

Guidance for Claude Code working in this repository.

## Project

mrcampbell.org is the official personal website of David Campbell, AI security researcher and
author. Its job is entity resolution: one authoritative page that search engines and people can
tie to the correct David Campbell. Accuracy beats impressiveness; every claim must be verifiable.

## Architecture

- Entirely static. No build step, no framework, no package.json, no backend.
- Hosted on GitHub Pages from `main` (see `CNAME`). Pushing to `main` deploys.
- `index.html`: single page with anchor sections `#about`, `#research`, `#publications`,
  `#speaking`, `#press`, `#contact`. All content is in the initial HTML; JS is only progressive
  enhancement (bio copy buttons, closing the `<details>` mobile menu).
- `css/site.css`: hand-written stylesheet. Palette tokens on `:root` (Bone `#EEEEE8`,
  Obsidian `#111210`, Signal Coral `#F15B40`) plus AA-safe derived shades. The page surface is
  Bone; `.dark` sections (nav, hero, research, contact) redefine the surface tokens for Obsidian. Components use only `--surface`,
  `--ink*`, `--rule*`, and `--coral-ink` so they work on either surface (pure coral fails on Bone).
- Fonts are self-hosted in `fonts/` (Canela Light/Bold, Inter variable latin).
- `images/`: canonical, EXIF-stripped images with descriptive names. The identity image is
  `images/david-campbell-headshot.jpg` (1200x1560). `assets/` holds legacy originals that are
  no longer referenced.
- `404.html`, `robots.txt`, `sitemap.xml` (with image entries), `_config.yml` (excludes repo docs
  from the published site).

## Structured data

JSON-LD lives in the `<head>` of `index.html` as one `@graph`. The Person entity's permanent ID is
`https://mrcampbell.org/#person`; reference it by `@id`, never duplicate it. Keep structured data
consistent with visible content. Only add `sameAs` URLs verified to belong to this David Campbell.

## Content rules

- Use the `david-professional-context` skill for any bio or copy change.
- No em dashes in site copy. Oxford comma.
- List only publicly disclosed past roles; never describe any current employment. Do not embellish government work.
- When content changes, update `dateModified` in the ProfilePage JSON-LD and `lastmod` in
  `sitemap.xml`.

## Local preview

```bash
python3 -m http.server 8000
```

Forms post directly to Web3Forms; analytics is GA4 (`G-X23RLXG0FF`).
