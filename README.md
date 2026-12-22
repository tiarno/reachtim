# reachtim.com

A static site. Markdown and YAML in `content/`, Jinja2 templates in `templates/`,
a single `build.py` that turns one into the other and writes `dist/`. No npm, no
framework, nothing to run on the server.

## Setup

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

## Build

```bash
.venv/bin/python build.py            # -> dist/
.venv/bin/python build.py --serve    # -> dist/, then http://localhost:8000
```

`dist/` is disposable and gitignored. It is also exactly what gets uploaded.

## Deploying

Live at <https://reachtim.com> on Porkbun static hosting.

```bash
.venv/bin/python tools/check_build.py     # validate first
export FTP_HOST=pixie-ss1-ftp.porkbun.com
export FTP_USER=reachtim.com
export FTP_PASS=...                       # from the Porkbun panel
# or, with a local gitignored .env holding those three: set -a; . ./.env; set +a
.venv/bin/python tools/deploy.py --prune
```

`check_build.py` verifies every internal link, asset, anchor and legacy redirect
resolves, that the feed and sitemap parse, and reports which external hosts are
linked. `deploy.py` uploads `dist/` over FTPS; `--prune` deletes remote files
that `dist/` no longer contains, and `--dry-run` shows the plan without changing
anything.

**Credentials come from the environment, never from a file in this repo** — it
is public.

Every internal URL is root-absolute (`/static/...`, `/articles/...`), so the
contents of `dist/` go at the web root and opening `dist/index.html` off the
filesystem will not load CSS.

Two things about this host worth knowing before debugging it:

- **TLS is required.** Plain FTP is refused, so `deploy.py` uses `FTP_TLS` and
  protects the data channel as well as the control channel.
- **Its vsFTPd does not implement `MLSD`.** Walking the remote tree has to parse
  traditional unix `LIST` output. Uploads also get reset mid-run fairly often,
  so `deploy.py` retries, reconnects, and skips files the server already has
  (same size and same sha256 in `.deploy-manifest.json`, which it keeps on the
  server) — re-running a failed deploy is cheap.

## Adding content

**An article** — drop a Markdown file in `content/articles/` with frontmatter:

```yaml
---
title: "Reading Binary Data with Python"
slug: reading-binary-data-python     # becomes /articles/<slug>.html
legacy_slug: reading-binary-data-with-python   # optional; old Pelican URL
date: 2020-01-20
category: Python
tags: [Python, hacking]
summary: "Two ways to read binary data into a Python data structure."
math: true                            # optional; loads KaTeX on this page only
---
```

Articles sort newest-first automatically. `legacy_slug` generates a redirect stub
at `/<legacy_slug>.html` pointing at the new URL — that is how the old blog's
inbound links keep working. Omit it for anything new.

**A gallery piece** — add an entry to the relevant file in `content/galleries/`
and put the image in `static/img/<dir>/`:

```yaml
- file: crystal-19-something.jpg
  title: Descriptive label
  alt: What the image shows, for screen readers.   # required
  caption: The line printed under the plate.
```

Then re-run `tools/optimize_assets.py` (below) and `build.py`. The build fails
if a `file:` is missing from disk or an `alt:` is blank, rather than shipping a
broken or inaccessible image.

**A whole new gallery** — add a YAML file to `content/galleries/`. A gallery with
an empty `pieces:` list is skipped entirely: no page, no nav entry, no sitemap
row. That is how `crystals` sat dormant until its images arrived.

`mount:` sets the aspect ratio of the mat opening, matched to each collection's
dominant format (`4 / 3` crystals and curtains, `1 / 1` math art). Pieces are
never cropped — they are centred in the opening.

## Tools

| Script | What it does | When to run |
| --- | --- | --- |
| `tools/optimize_assets.py` | Minifies SVGs in place, renders AVIF/WebP/JPEG derivatives, writes `static/img/manifest.json` | After adding or replacing any gallery image |
| `tools/make_icons.py` | Favicon set (a six-stroke mark), web manifest, and the 1200×630 social card set in Spectral | Only if the favicon or the card's text changes |
| `tools/check_build.py` | Validates `dist/` | Before every upload |
| `tools/normalize_frontmatter.py` | Converts Pelican `Key: value` headers to YAML frontmatter | Only when migrating more articles from the old blog |

`optimize_assets.py` needs Chrome or Edge to rasterize SVGs; both ship on
Windows. Without one it still minifies and still handles the raster images.

## How it is put together

Markdown goes through **python-markdown**, which is the same library Pelican used
for the original blog. That is deliberate: the articles still carry Pelican's
`:::python` / `#!python` CodeHilite fences and `{: .callout}` attr_list syntax,
and those are read natively rather than by regex that would drift.

Two things the build does that are easy to miss:

- **Headings are demoted one level.** Articles start their sections at `#`,
  because Pelican kept the title in the frontmatter. Rendering that as-is would
  put a second `<h1>` in the document, so every heading shifts down one.
- **Contents levels are rebased per article.** Some articles start sections at
  `#`, others at `##`. The contents list indents by relative depth, so both
  render identically.

Syntax highlighting is Pygments at build time; there is no client-side
highlighter. KaTeX is self-hosted and loads only on pages with `math: true`.
Fonts are self-hosted woff2. **The site makes no third-party requests at all** —
the home page is 8 requests and about 87 KB over the wire, most of it font.

## Design

Warm off-white page, dark warm ink for type, and very little else. The work
supplies the colour — photographs, drawings, syntax highlighting — and the page
stays out of its way. Code samples are the one inversion, sitting as dark blocks
on the light page.

Accents come from the art: deep teal for the technical side, deep ochre for the
art side. Both are darkened well past their source values so that small text
clears WCAG AA against this background — the same reason the Pygments comment
colour is lighter than it looks like it should be against the code block.

There is no ornament. Type carries the page: Spectral for headings and text,
IBM Plex Mono only where the content is code or data (code, dates, tags,
tables, diagram captions). Navigation, contents lists and captions are set in
the text face, not as small-caps or monospace labels.

Each collection on the Art page shows a cover image, and the Art section on
the home page shows the first gallery's cover. A gallery's YAML can name its
cover with `cover: <file>`; otherwise the first piece is used, and the build
fails if `cover` names a file that is not one of the pieces.

Article tables are wrapped in a `.table-wrap` box that scrolls sideways, so a
wide table never widens the page on a phone.

## Open items

- **The crystal images are the 450px copies from the Facebook album export.** If
  the camera originals turn up, drop them in over the current files and re-run
  `optimize_assets.py`; the plates would look better on a 2x display.
- Gallery titles are descriptive labels — the palette of a curtain sheet, the form
  in a crystal frame — not titles Tim gave the pieces. He has confirmed these are
  fine to keep for now.
- The curtains are generated, not hand-drawn (confirmed 2026-07-30). The
  generator is `ribbons.py` in `~/work/ribbons`, whose README documents the
  displacement-field maths, the fold thresholds, and the ten versions it took to
  stop looking like gauze. Captions are written from that.
- The math-art SVGs are Tim's own work (confirmed 2026-07-30). An earlier note in
  the repo said they were downloaded from mathart.app, which is not the case.
- Two images previously in the curtain gallery (`1vldoc6mp8dh1.jpg`,
  `uixya5fmp8dh1.jpg`) were not Tim's and have been removed. They remain in git
  history in commits before 2026-07-30.
