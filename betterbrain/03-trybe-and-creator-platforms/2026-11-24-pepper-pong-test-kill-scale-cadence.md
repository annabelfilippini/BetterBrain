# Pepper Pong: how testing ad sets get launched, killed and promoted (24 Nov 2026)

Read from Ads Manager (account 5382301595183302), Testing_Trybe campaign: the ad set table (last 30 days, Oct 25 – Nov 23) and the campaign change history. Companion to the 13 Nov analysis. No written rule exists in the account; everything below is read from what was done and when.

## Short version

- Launches happen roughly every 2 days. Kills do not. Kills happen in review sweeps every few days, and one sweep closes everything whose read is done, however old it is.
- Launches are automated. Every ad set and ad in Testing_Trybe is created by a system user named `experimentsync` (most likely Trybe's Meta sync). Humans only turn things off and change budgets.
- Decisions are made by one person. Every off-switch and budget change in the window is by Daniel Vilk.
- The 2-day cadence is the launch rhythm, and the only "2-day" kill is the obvious loser: ~3 purchases or fewer at $100+ CPA by $270–$360 of spend.

## Launch pattern (automated)

- Batches created on Nov 13, 15, 18, 19, 20, 22, 23 in the current window (earlier: Oct 29, 30, 31, Nov 2, 4, 5, 7, 11).
- Each launch is 1–7 ad sets at once, created in a few minutes in the morning (8:20 AM, 10:13 AM, 11:32 AM MT seen).
- Ad set = one creator (`BradyRees-1120`) or a mixed batch (`Mixed CE-1120`), 2–5 videos each, named by letter so batches are easy to count (Mixed BV … CI in 5 days).
- Budget: $75/day for most Nov 15–20 launches, $100/day for Nov 13 and Nov 22–23. Highest volume, no cap, 7-day click.
- The same creator can get A/B/C ad sets on one day (BradyRees-1115 A, B, C) to test different videos separately.

## Kill pattern (manual, in sweeps)

The change history shows the rhythm:

- Nov 20, 9:02 PM: one ad switched off (a Brady Rees video).
- Nov 21, 1:39 PM: one ad set switched off (LindseyTilton-1118: 1 purchase, $271 CPA, 3 days old).
- Nov 22, 7:31–7:43 AM (Sunday): 17 ad sets switched off in 12 minutes, plus individual ads pruned inside the ad sets that stayed on. Ages at kill: 3 days to 23 days.

What got killed in the Nov 22 sweep, by type:

| Type | Examples | Spend at kill | Age at kill |
|---|---|---|---|
| Clear loser | JustinBrian-1119 (2 purchases, $135 CPA), Mixed BZ-1118 (5, $60), Mixed BX-1118 (6, $51) | $270–$310 | 3–4 days |
| Finished read, mid performer | GwenSaxby-1113 ($51), MaxMcCollins-1113 ($75), ChloeRivera-1115 ($64), Mixed BT-1115 ($52), BradyRees-1115 B ($53) | $520–$690 | 7–9 days |
| Finished read, winner (promoted) | BradyRees-1115 A ($44, 20 purchases), LindseyTilton-1113 ($43, 20), SabrynaAdrianson-1113 ($45, 19), EmilyCarrie-1113 ($57, 15) | $850–$880 | 7–9 days |
| Long-running top test set | Mixed AU-1030 ($39, 58 purchases), AndrewSilveira-1104 ($51, 35), Mixed BE Bundle-1105 ($47, 36) | $1,680–$2,290 | 17–23 days |

Reading across all 99 ad sets with spend in the window:

- Ad sets with ≤3 purchases and CPA above ~$100 are off by $270–$360 (3–4 days at $75–100/day). Examples: BradyRees-1113 A (1 purchase, $335), MatthewNzasi-1113 (3, $360), ShelbySchaefer-1113 (3, $315), BradyRees-GroundStop-1113 (3, $310).
- Ad sets at $40–$60 CPA run to $600–$900 (about 15–20 purchases, 7–9 days) before a decision. That is the "enough data" bar: roughly 15+ purchases on 7-day click.
- The best test sets are not killed when they win. They keep running 2–3 weeks as cheap purchase volume (AU-1030 took $2,289 at $39 CPA) and are closed in a later sweep.
- Nothing launched before Nov 18 is still on. The 14 active ad sets are all from Nov 18–23.

Pruning inside a surviving batch: in Mixed BY-1118 (kept on), Daniel switched off individual videos (Kyle Egloff, Logan Robbins, two Sabryna Adrianson, Justin Brian) on Nov 22, then raised the ad set budget from $75 to $100/day on Nov 23. So "scale" inside testing means: cut the losing videos, give the survivors more budget.

## Scale pattern

- Scaling is not done by raising testing budgets much. A winning video is copied into the cost-capped scaling campaigns (Brand, Partner, Whitelist, Evergreen, Fresh) and the cost cap decides spend. See the 13 Nov analysis, section 3.
- The one in-test scale move seen: $75 → $100/day on a batch after pruning.
- Winner bar from what was promoted this window: ~$43–$57 CPA with 15–20 purchases at $850+ of test spend.

## What this means for BetterBrain

- Copy the launch rhythm, not a 2-day kill rule. Launch small batches every 2 days; review every 3–4 days; kill only the obvious losers early (≤3 purchases, CPA 2x target, ~$300 in).
- Give anything near target CPA enough spend to reach ~15 purchases before judging. At BetterBrain's price point that may be fewer purchases, but the principle is a minimum number of conversions, not a number of days.
- Name batches so they can be counted and compared (letter + launch date).
- One owner for off-switches and budgets; automation for launches. Trybe's sync can do the launch side.
- Keep winners in testing for a while as cheap volume; promotion into scaling and closing the test set are separate decisions.

## Notes

- "Date last edited" and ROAS per ad set were not read (columns off screen). CPA is used throughout; at Pepper Pong's AOV a $58 CPA is about 2.1 ROAS.
- The change history only loads about 200 events, so sweeps before Nov 20 were inferred from spend-at-kill, not timestamps.
- The account still shows an unpublished draft ("Review and publish (1)"), same as on Nov 13. It was not touched.
