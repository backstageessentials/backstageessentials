# backstageessentials.com

Static site for Backstage Essentials LLC. Hosted on Cloudflare Pages, which
deploys automatically on every commit to `main`.

## Structure

Seven sheets, all listed in `sitemap.xml`. Every sheet is an `index.html`
inside its own folder, except the homepage, which sits at the root.

| Sheet | Page | File |
|---|---|---|
| 1 | Home / index | `index.html` |
| 2 | Backstage Essentials (the stagehand book) | `book/index.html` |
| 3 | AV Installation (the second book) | `av-installation/index.html` |
| 4 | AV and live event systems | `av/index.html` |
| 5 | Teaching | `teaching/index.html` |
| 6 | Lighting design | `lighting/index.html` |
| 7 | Curriculum vitae | `cv/index.html` |

Other pages, not in the sitemap:

| Page | File | Notes |
|---|---|---|
| Accessibility statement | `accessibility/index.html` | Linked from every footer |
| Course sheet | `course/index.html` | Unlisted, noindex |
| Practice tools | `microsims/*.html` | Six drills, noindex |
| Error page | `404.html` | Served for missing URLs |

**Every sheet is named `index.html`.** Uploading one to the wrong folder
replaces a different page. Check the path, not the filename.

Each sheet carries the same seven link nav and its own "N of 7" number. Adding
or removing a sheet means editing the nav on every page, the homepage sheet
index, the 404 page, and `sitemap.xml`.

## Everything else lives at the root

- `favicon.ico`, `favicon-16.png`, `favicon-32.png`, `favicon-512.png`,
  `apple-touch-icon.png` — must stay at the root; the pages link to `/favicon.ico`
- `share-card.jpg` — 1200x630 link preview image for Open Graph and Twitter
- `plot-strega-detail.webp` — light plot detail on the homepage
- `book-cover-art.webp` — cover art
- Production photographs: `west-side-story`, `spider-woman`, `the-birds`,
  `legacy-of-light`, `img-1775`, `img-1783`, `elf-jr` (all `.webp`)
- `Larsen_CV_FINAL.pdf` (four pages) and `Larsen_Resume.pdf` (two pages)
- `robots.txt`, `sitemap.xml` — the sitemap lists the seven sheets
- `_redirects` — legacy Squarespace URLs, read by Cloudflare Pages
- `_headers` — Cloudflare Pages security header (HSTS).
- `_gn-index.html` — graphic novel version of the homepage. Noindex.
- `_gn-av.html` — graphic novel version of the AV page. Noindex.
- `_gn.css` — graphic novel visual language (panels, halftone, caption boxes).

## Deploying

Commit to `main` and push from Terminal in `~/Code/backstageessentials`.
Cloudflare rebuilds on its own.

If you ever upload through the GitHub web interface instead, folders can drop
when files are dragged in. Open the page's folder in GitHub first, then
**Add file → Upload files** from inside it.

After a deploy that changes page content, purge the Cloudflare cache
(**Caching → Configuration → Purge Everything**) and check the result in a
private browser window.

## Design

Paper, drafting grid, blueline ink. Courier Prime carries the paperwork layer
(headings, schedules, title blocks, numbers). Public Sans carries reading text.
Caveat appears only on the homepage, for handwritten annotation.

Shared styles live in `css/architecture.css`, `css/paper.css`, and
`css/callouts.css`. Colors are declared once as custom properties in
`architecture.css`: `--paper`, `--blue`, `--red`, `--graphite`, `--mat`.
Fonts are self hosted in `fonts/`.

The homepage is the marked-up working copy — drafting tape, a coffee ring, a
stamp, elements a fraction off square. The interior sheets are clean. Keep
that split.

## Images

Keep production photographs under about 200 KB. Resize to 1600 px on the long
edge and save as WebP at quality 84.
