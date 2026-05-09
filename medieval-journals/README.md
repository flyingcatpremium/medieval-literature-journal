# Scriptorium · 中世纪文学期刊馆

A bilingual, data-driven directory of journals on medieval English literature. The home page mirrors a faculty-directory layout (sidebar of journal cards + main detail panel with editable fields). All data lives in the browser's `localStorage` so it works as a pure static site — Cloudflare Pages, GitHub Pages, S3, anything that serves files.

## File layout

```
medieval-journals/
├── index.html            ← homepage (data-driven, JS-rendered)
├── assets/site.css       ← homepage stylesheet
├── seed-data.json        ← starter data (2 journals, importable via "导入 JSON")
├── chaucer-review/       ← legacy Project MUSE-style sub-site (optional)
├── yearbook-langland/    ← legacy BREPOLS Online-style sub-site (optional)
├── choice-reviews/       ← legacy redirect stubs (safe to delete)
├── .gitignore
└── README.md
```

The `chaucer-review/` and `yearbook-langland/` folders contain the older mock journal sub-sites. They aren't linked from the new homepage but still serve, in case you want to use them as supplementary archive pages.

## What's filled in

The two seed journals (Chaucer Review, Langland Yearbook) come pre-populated with **factual metadata only** (publisher, ISSN, founded year, frequency, subject, official URLs, editor names with affiliations) plus an original-prose About paragraph in both Chinese and English. The Current / Previous Issues / Submissions tabs link out to the publishers' official pages — they don't reproduce article-level content (titles, authors, abstracts), which is journal property. You can paste real TOCs into those tabs yourself once you have access.

Source verification:

- *The Chaucer Review* — [Penn State University Press](https://www.psupress.org/journals/jnls_chaucer.html), [Project MUSE](https://muse.jhu.edu/journal/202), [JSTOR](https://www.jstor.org/journal/chaucerrev), [Wikipedia](https://en.wikipedia.org/wiki/The_Chaucer_Review).
- *The Yearbook of Langland Studies* — [Brepols series page](https://www.brepols.net/series/yls), [BREPOLS Online](https://www.brepolsonline.net/loi/yls), [International Piers Plowman Society](https://piersplowman.org/yls/).

## Preview locally

```bash
cd medieval-journals
python -m http.server 8080
# open http://localhost:8080
```

Or just double-click `index.html`.

## Adding more journals

In the running site:

1. Click **+ 添加期刊** (top-right or in the sidebar).
2. Enter the English name (required), Chinese name (optional), and pick a cover image (optional — a default is auto-generated).
3. Click **添加**. The new journal appears in the sidebar and opens.
4. Click any field (publisher, ISSN, etc.) to edit inline. Click any tab body to paste content.

To save your edits permanently across machines: hit **导出 JSON** (top-right) and check the file in to git as `seed-data.json` — it'll become the new starter data for fresh visitors.

## Deploy to Cloudflare Pages via GitHub

You said you already have a repo. Drop these files into it (or create a `scriptorium/` subfolder), then:

```bash
cd <your-repo>
# if the project sits at the repo root:
cp -r /path/to/medieval-journals/. .

git add .
git commit -m "Add Scriptorium medieval-journals directory"
git push origin main
```

Then connect Cloudflare Pages to the repo:

1. <https://dash.cloudflare.com/> → **Workers & Pages** → **Create application** → **Pages** → **Connect to Git**.
2. Pick your GitHub account, authorize Cloudflare for the repo.
3. **Project name**: anything, e.g. `scriptorium`.
4. **Production branch**: `main` (or whatever you push to).
5. **Build settings** (this is a pure static site, no build step):
   - **Framework preset**: *None*
   - **Build command**: *leave blank*
   - **Build output directory**: `/` (or your subfolder, e.g. `medieval-journals` if the files aren't at repo root)
6. Click **Save and Deploy**. First deploy takes ~30 seconds. URL: `<project-name>.pages.dev`.
7. Every `git push` to `main` after that auto-redeploys within a minute.

**Custom domain (optional):** Pages project → **Custom domains** → add your domain → follow the DNS instructions (Cloudflare will set the records automatically if your domain is on Cloudflare DNS).

## Replacing covers with real images

Each journal stores its cover in the JSON `cover` field as a `data:image/...;base64,...` string. Two ways to set one:

- **In the running site**: drag any image file onto the big cover in the main panel, or onto a sidebar thumbnail. It saves to localStorage immediately and shows in both the small thumbnail and the big cover (single source).
- **In `seed-data.json`**: paste a data URL into the `cover` field, or use a regular URL/path string and the page will render it as `<img src="...">`.

To reset a single cover back to the auto-generated one, click the **还原默认封面** button in the main panel actions row.

## Reset / migrate / restore

- **Reset** (top-right) — clears localStorage and reloads the seed data baked into `index.html`.
- **导出 JSON** — downloads everything as `scriptorium-journals-YYYY-MM-DD.json`.
- **导入 JSON** — overwrites localStorage from a JSON file (e.g. the seed-data.json above, or a previous export).

Settings keys used: `localStorage["scriptorium.journals.v3"]`.

## Notes on copyright

All HTML/CSS/JS in this scaffold is original. The seed entries contain only factual metadata (publisher, ISSN, founding year, editors with affiliations) plus a short original-prose About paragraph; they link out to publisher pages rather than reproducing article-level content. If you paste real article titles / abstracts / TOCs into the Current or Previous tabs, double-check that you have rights to publish them on your domain — fair-use citation of titles and bibliographic data is generally fine, but full abstracts and articles typically aren't.

## Tech

Pure static. No build step, no framework. Vanilla JS for state management, contenteditable for inline editing, FileReader + base64 for cover uploads, localStorage for persistence. Loads three Google Fonts at runtime (Source Sans 3, Source Serif 4, Noto Serif SC).
