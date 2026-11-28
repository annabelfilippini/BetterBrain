# Trybe creator ads dashboard — 28 Nov 2026

Next.js app (`bb-creator-dash`, deploy to Vercel) that pulls live from Meta `act_683314079882811` and shows Brian's five metrics per creator and per ad, with a print-ready report per creator. Built 28 Nov; source zip in the chat of that date.

## Metric definitions (from the Nov 24 "Growth with Annabel" call) — these are the hover tooltips

1. **Cost per eligible** = spend ÷ Event B (eligibility check passed). The one Brian cares about most. Account drifted $30–40 → ~$70 since HIPAA/tracking changes; ~$50 is strong.
2. **Cost per Event C** = spend ÷ Event C (add-payment-info / booking). Low counts often = attribution gap, not creative.
3. **CPM** = spend per 1,000 impressions. Pure delivery cost; account CPMs up ~30% recently, $60s–80s normal.
4. **CTR** = link clicks ÷ impressions. Does the hook earn the tap. ~2–3% typical; 5%+ really high.
5. **Cost per landing page view** = spend ÷ LPVs. ~$1 is awesome.

Funnel read: CPM → CTR → cost per LPV → cost per eligible / Event C.

## How it works

- Data: Meta Marketing API with a user token (`ads_read`, `read_insights`) from Annabel's own login — works with any role on the ad account, no admin needed. Long-lived token ≈60 days; a System User token from Brian would be permanent. No scraping / agent-browser.
- Creator ads = ad name contains `trybe=` (Trybe's `trybe=<submission ID>` suffix). Creator name parsed from the ad name; overrides in `creator-map.json`.
- Event B / Event C are custom conversions (`offsite_conversion.custom.<id>`); chosen once in the dashboard Settings panel or via env vars (`scripts/discover-action-types.mjs` lists them).
- Account-wide benchmark for the same window on every tile (▲/▼ vs account).
- Maturity flag per ad (Brian's bar): ≥7 days live, ≥$300 spend, ≥10 eligibles → "mature", else "too early to call". "Best cut" per creator = lowest cost per eligible among mature ads.
- Reload button = clear server cache → re-pull Meta → reload page. Otherwise cached 10 min.
- Exports: CSV (all ads or per creator) and `/report?creator=…` print-to-PDF page with plain-English definitions for the creator.

## Open items

- Get token + confirm which custom conversion IDs are Event B and Event C.
- Confirm Trybe's actual ad-name format once more ads launch; adjust parse rule / creator-map if needed.
- Deploy to Vercel; consider Vercel password protection before sharing the URL.
