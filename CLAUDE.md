# trh-price-data — how to update this feed

This repo is the data feed for **texasroadhouseusamenu.com** (owner: Shahbaz Ali). The site's WordPress plugin *TRH Price Engine* pulls `items.csv`, `events.csv`, `meta.json`, `pages.json` and `pages/*.html` from the repo root every hour. Whatever is pushed to `main` goes live on the site within ~1 hour. The owner does not review each push, so accuracy is on you.

## Layout
- `src/data/items.csv` — master prices. Columns: id,name,category,price,price_max,calories,serves,note,status,verified_on,sources,force
- `src/data/events.csv` — holidays/events. `rule` computes the date (fixed:MM-DD, nth:N:dow:M, last:dow:M, easter, +N offsets). `confirmed` = yes only when the official terms for THIS year are published.
- `src/pages/*.html` — page sources with a `---` header (type, slug, title, seo_title, meta, focus, category, status, takeover). Body = Gutenberg block HTML that uses the plugin shortcodes ([trh_price], [trh_range], [trh_table], [trh_holiday], [trh_event], [trh_updated], [trh_holiday_table], [trh_countdown]).
- `src/tools/build_feed.py` — builds the root feed: `python3 src/tools/build_feed.py . --verified YYYY-MM-DD`
- `src/trh-price-engine.php` — plugin source; copy to `plugin/trh-price-engine/` and re-zip when changed.
- Never edit root `items.csv`, `events.csv`, `pages/` by hand — edit `src/`, then build.
- `src/redirects.json` — 301 redirects (from → to). The plugin only redirects once the target is published, and drops the old URL from the Yoast sitemap.
- `src/sections.json` + `src/sections/*.html` — replace ONE H2 section (matched by heading text, up to the next H2) on an existing page. Use `requires` = slug that must be live first. Only for small, targeted fixes.

## Data sources (Nov 30, 2026 audit)
- Official first-party data only for facts: prices = texasroadhouse.com online-ordering menus (src/data/official/), hours = official location pages, calories/allergens/drink list = Texas Roadhouse nutrition + allergen menus on Nutritionix (src/data/official/). Competitor menu sites are never a source.
- The site is edited by the Roadhouse Price Guide Editorial Team. Never invent a named editor, credentials, visits or first-hand experience. (Owner, Dec 14, 2026: 'Justin Samuel' was only a name kept for the site, not a real editor — never use it.)
- Steak/Ribs/Appetizers pages were merged into the homepage (301s). One full menu lives on the homepage; don't create category or item pages.

## Price rules
- Sources legend is in README.md (A–E). Prefer sources that state a method (online-ordering menus, many stores). Ignore delivery-app prices (inflated).
- `price` = typical U.S. price. `crosschecked` + `verified_on` = today only when 2+ independent sources agree within ~$1. Otherwise `estimate`, and when sources disagree put the low in `price` and the high in `price_max`.
- Keep `id` values stable — pages reference them. New items get new ids; removed items get `status = discontinued` (don't delete rows).
- The plugin holds back moves >30% unless `force=1`. Only set force after confirming the change in 2 sources.
- Only numbers come from other sites. Never copy their wording.

## Content rules
- Meta descriptions must be 70–158 characters (the build refuses longer ones; Bing flags >160).
- Few, useful pages (2–4 a month max). After the Nov 2026 core update: no new page if an existing page already answers the query (Google picked the Hours page over the Thanksgiving/Christmas pages and the homepage over the Steak page). Consolidate instead, with a 301 in redirects.json.
- Never claim first-hand visits, receipts or personal experience the site does not have.
- Each page answers a real search question, starts with a 40–60 word direct answer, links official/news sources, and says it's an independent guide.
- Never claim an offer is confirmed for this year without an official or news source dated this year. Use [trh_event] — it shows "not yet confirmed" until `confirmed = yes`.
- Evergreen slugs without years. In seo_title/meta use Yoast's native %%currentyear%% for the year (the editor preview understands it). %%trh_month_year%% is replaced at build time with the verified month. Never leave %%trh_...%% in pages.json.
- `takeover: true` lets a page overwrite an existing page the owner wrote (only works if the owner enabled it). Use only for full, better rewrites.

## Page design (keep every page consistent)
- Add `google-anno-skip` to the answer, sources and hand-made table classes (as below) so AdSense "Ad intents" links/chips stay out of key content.
- Start the body with `[trh_badge]` in a wp:shortcode block, then a direct, natural answer paragraph as `<!-- wp:paragraph {"className":"trh-answer google-anno-skip"} --><p class="trh-answer google-anno-skip">…</p>` (no "Quick answer:" label — it made every page look templated).
- Tables always get `footer="0"` (the badge at the top already says where prices come from; repeating it under every table is boilerplate).
- Prices only via `[trh_table]` / `[trh_price]` / `[trh_range]`; holidays via `[trh_holiday_table]`; offers via `[trh_event]`.
- Hand-made tables: `<!-- wp:table {"className":"trh-core google-anno-skip"} -->` + `<figure class="wp-block-table trh-core google-anno-skip">` (styled + protected from widget injection).
- End with the sources paragraph: `<!-- wp:paragraph {"className":"trh-sources google-anno-skip"} --><p class="trh-sources google-anno-skip">Sources: … Independent guide — not affiliated with Texas Roadhouse.</p>`.

## Commit
Commit as Claude with the session attribution lines, push to `main`, then verify with WebFetch of the raw URL.

## Recovery freeze (Dec 13, 2026 — after the Dec 8 spam update)
- No new pages, no slug changes, no title rewrites. Page edits only to fix a clear factual error, batched at most once a week.
- Dec 14, 2026 owner decision (stricter, overrides the line above): daily runs are READ AND REPORT ONLY — no publishing, no edits, no price/badge/title changes, no Sync now. A factual-fix batch (max one a week) and the Dec 20–22 holiday-hours update each need a separate live owner approval. Phase 2 data stays offline until ~2 weeks after the December core update ends. See src/WORKLOG.md 'READ-AND-REPORT FREEZE'.
- Data checks can run daily, but don't rebuild/publish pages just to change dates. One date signal per page (the badge); no "re-checked <date>" lines in body text.
- Never show prices that come from other menu sites. Alcohol prices only with a named source, date, and one-restaurant/reported wording (e.g. Tasting Table, March 2026); never unsourced, never from competitor menu sites, never presented as chain-wide.
- Site identity: "Roadhouse Price Guide" (unofficial). Never link the brand's official social accounts as if they were ours; Menu/Offer JSON-LD stays off.
- Do not click "Request indexing" in Search Console (owner does it).
