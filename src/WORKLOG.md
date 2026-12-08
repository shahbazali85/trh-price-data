# Daily work log — texasroadhouseusamenu.com

Read this first every run. Add one dated entry at the top of "Log" after each run (what changed, sources, what's next). Keep "Open items" current. Not published to the site (the build only copies data/pages).

## Open items (oldest first)
- Sized steaks (6/8/11/16 oz etc.) are from only 7 restaurants: the /api/olo/products/{id}/modifiers endpoint triggers Cloudflare 403 quickly. Add 2–3 restaurants per run, ~10 s apart, stop at the first 403.
- Hours page: re-check for 2026 Christmas Eve / NYE / NYD hours (official location pages or dated 2026 news) every run until Dec 31; page now says "not announced" — update table + FAQ + events.csv when a source appears.
- Gift card page: the $5-per-$30 holiday bonus rests only on deal sites (not an allowed source per CLAUDE.md) — find a dated news/official source or reword (Wed job). Official gift card page (Dec 8) shows no bonus, but does show 10% of gift card sales to Homes For Our Troops and 10% off bulk orders of $1,000+ — worth adding with that source. Remove/update the Dec 30 wording after Dec 30.
- Hours page pre-existing unsourced lines: "roughly $105 before tax" (hard-coded price), "busiest to-go days", "catering 2–3 days' notice", "weekday lunch is slow" — soften or source.
- Holiday gift card bonus 2026 (Specials page): confirm only from texasroadhouse.com or a dated 2026 news source.
- Legacy /chain-update/ category archive still indexed — decide noindex or 301.
- January: author page + schema for Justin Samuel, Texas Roadhouse vs Outback/LongHorn price comparison, original photos, Family Meals page decision.
- Dec 2026 Google core update was pre-announced (Nov 24) — watch Search Status Dashboard; don't panic-edit during the rollout.

## Baseline (Dec 7, 2026)
- GSC: ~11–21 clicks/day, homepage avg position ~14. Up: Specials, Early Dine. Down: Senior Discount, Drinks. Bing unaffected.
- Competitors: texas-roadhouse-menus.us (614-store data) ranks #2 for "texas roadhouse menu with prices" and above us for senior discount / drinks; Facebook answer pages and dealsonmeals.app rank for specials.
- Prices: 42 restaurants in 32 states (src/data/official/2026-12-07-basket.csv, -hist.txt). Basket $68.45–$86.95, median $72.95.

## Log
- 2026-12-08 (Tue, search-demand gaps): GSC 28d showed Hours page at pos 7–10 with 0 clicks for "is texas roadhouse open on new years day" (1,317 impr), "new years eve" (983), "christmas" (964), "christmas eve" (629), "when does texas roadhouse close" (597). Hours page: new H2 "Is Texas Roadhouse open on Christmas Eve, Christmas Day and New Year's?" with a 4-row table (2025 sources only; NYE/NYD "not announced"), official hours table from 5 location pages (KY, PA, FL, TX, AZ; raw src/data/official/2026-12-08-hours.csv), 4 new FAQs, linked sources (replacing unlinked Parade). Found Parade's "company website" quote links to texas-roadhouse-menus.us — don't use Parade for this. events.csv holiday statuses made honest ("Varies — hours not announced"); fixed gift card card that rendered "Black Friday 2027 … not yet confirmed for 2027". build default stores text → 42 restaurants/32 states. Reviewer agent: 12 fixes, all applied except gift-card source (open item). Prices not re-verified (verified stays 2026-12-07). GSC 7d vs prev 7d: clicks 104 vs 139, impr 13K vs 17K, avg pos 10.7 vs 9.1 (Dec core update rollout likely). Specials up (31 vs 10 clicks); Senior Discount, Drinks, Catering, Gift Card down. Chrome lost internet for a while after the push (Google Trends timed out); later the same day the plugin had pulled the change: Hours + Gift Card pages verified live (no raw shortcodes, holiday list shows 'Varies — hours not announced', no 'Black Friday 2027' card) and indexing requested for both in GSC.
- 2026-12-07: 42-restaurant official price expansion (46 items re-centred on medians), homepage basket section + raw data link, Senior Discount + Specials rebuilt (takeover), indexing requested for the homepage.
