# backstageessentials.com

Static site for Backstage Essentials LLC. Hosted on Cloudflare Pages, which
deploys automatically on every commit to `main`.

## Structure

Seven numbered sheets, three resource pages, and several unlisted pages.
All pages are `index.html` inside their own folders, except the homepage,
which sits at the root.

### Numbered sheets (sitemap)

| Sheet | Page | URL |
|---|---|---|
| 1 | Home / index | `/` |
| 2 | Backstage Essentials (the stagehand book) | `/book/` |
| 3 | AV Installation (the second book) | `/av-installation/` |
| 4 | AV and live event systems | `/av/` |
| 5 | Teaching | `/teaching/` |
| 6 | Lighting design | `/lighting/` |
| 7 | Curriculum vitae | `/cv/` |
| C | Online course (Online Stagehand Technician Course, sold on Payhip) | `/course/` |

### Resource pages (sitemap)

The hub page `/resources/` lists all of them. Every resource page's "resources" breadcrumb links to it, and it is in every sheetnav.

Three resource pages, each linked in every page's sheetnav as R1, R2, or R3.

| Resource | Sheetnav label | URL |
|---|---|---|
| Stage safety basics | R1 | `/resources/stage-safety-basics/` |
| AV installation basics | R2 | `/resources/av-installation-basics/` |
| Lighting design 101 | R3 | `/resources/lighting-design-101/` |
| Stagehand crew roles | hub only (no sheetnav label) | `/resources/stagehand-crew-roles/` |
| How to read a call sheet | hub only | `/resources/how-to-read-a-call-sheet/` |
| Radio call and response | hub only | `/resources/radio-call-and-response/` |
| What to bring to your first call | hub only | `/resources/what-to-bring-to-a-stagehand-call/` |
| Union and non union calls | hub only | `/resources/union-and-non-union-stagehand-calls/` |

### Unlisted pages

Not in the sitemap. Not linked from the main navigation.

| Page | File | Notes |
|---|---|---|
| Accessibility statement | `accessibility/index.html` | Linked from every footer |
| Practice tools | `microsims/*.html` | Six interactive drills, noindex |
  | `microsims/hazard-defense-match.html` | Hazard defense matching drill |
  | `microsims/hazard-to-ppe.html` | Hazard to PPE matching drill |
  | `microsims/lift-cost-calculator.html` | Lift cost calculator |
  | `microsims/should-i-cross.html` | Should I cross? decision tool |
  | `microsims/the-roles-flashcards.html` | The roles flashcards |
  | `microsims/zone-flashcards.html` | Zone flashcards |
| Error page | `404.html` | Served for missing URLs |
| Graphic novel homepage | `_gn-index.html` | Noindex |
| Graphic novel AV page | `_gn-av.html` | Noindex |

## Sitemap

`sitemap.xml` lists eleven URLs: the seven numbered sheets, the course
sheet, and the three resource pages. Each entry includes `lastmod`, `changefreq`, and `priority`.

## Outbound links

Every numbered sheet and every resource page includes an "Industry standards
and resources" section (or equivalent) linking to:

- **OSHA** (`osha.gov`) — safety standards
- **USITT** (`usitt.org`) — theatre guidelines and best practices
- **AVIXA** (`avixa.org`) — AV certification resources

Some pages also link to external publications (Rosco, Lee Filters, ETC)
and to the three resource pages from the book pages.

## Everything else lives at the root

- `favicon.ico`, `favicon-16.png`, `favicon-32.png`, `favicon-512.png`,
  `apple-touch-icon.png` — must stay at the root; the pages link to `/favicon.ico`
- `share-card.jpg` — 1200x630 link preview image for Open Graph and Twitter
- `plot-strega-detail.webp` — light plot detail on the homepage
- `book-cover-art.webp` — Routledge book cover (final design, released February 25, 2027),
  full size. The pages show `book-cover-art-1000.webp`, a 1000 px copy.
- Production photographs: `west-side-story`, `spider-woman`, `the-birds`,
  `legacy-of-light`, `img-1775`, `img-1783`, `elf-jr` (all `.webp`)
- `Larsen_CV_FINAL.pdf` (four pages) and `Larsen_Resume.pdf` (two pages)
- `robots.txt`, `sitemap.xml` — the sitemap lists the seven sheets, the
  course sheet, and three resource pages
- `_redirects` — legacy Squarespace URLs, read by Cloudflare Pages
- `_headers` — Cloudflare Pages security header (HSTS)
- `_gn-index.html` — graphic novel version of the homepage. Noindex.
- `_gn-av.html` — graphic novel version of the AV page. Noindex.
- `_gn.css` — graphic novel visual language (panels, halftone, caption boxes)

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

## Structured data

The course page carries Course structured data (JSON-LD) with the $99
price and `priceValidUntil` 2027-04-01. Change the price there when the
intro price ends.

## Images

Keep production photographs under about 200 KB. Resize to 1600 px on the
long edge and save as WebP at quality 84.
## Revisions (required on every change)

The site is drawn like a set of sheets, so every change that goes live gets a revision mark. Bill's rule, December 23, 2026.

1. Bump the rev letter of each sheet that changed, in the Sheet index on `/index.html`: the old letter goes in the struck `mk-del` span, the new letter follows it.
2. Update that sheet's title block DATE: the old date in `mk-del`, today's date in `mk-fix`, in the form `23 DEC 26`.
3. Add or update that sheet's row in the Revisions table on `/index.html`: sheet, title, new rev, and date. The table has no change column (Bill, December 23, 2026). The change is described in the pull request.
4. The index page's own title block date changes whenever the Revisions table does.
5. The Sheet index lists sheets 2 to 7, the Online course (C), and Resources (R). The resources guides have their own title blocks (date, no rev letter) and are covered by the Resources row. Update their title block date when a guide changes. A new sheet starts at rev. A, with no struck letter.

Do it in the same pull request as the change.
