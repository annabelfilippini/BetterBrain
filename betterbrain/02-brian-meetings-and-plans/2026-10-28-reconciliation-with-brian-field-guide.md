<!-- Source: ~/Documents/AI-OS/projects/betterbrain/research/2026-10-28-reconciliation-with-brian-field-guide.md -->

# Does the platform recommendation survive Brian's field guide?

Research note, 28 October 2026. Reconciles the 28 October platform deep dive with Brian Francis's "BetterBrain Creator Program Field Guide" (Claude artifact dated 27 October 2026, full text in `research_notes/Creator management platforms for BetterBrain/brian-onboarding-guide-2026-10-27.md`) and a public Meta Ad Library check the same day. The Google Drive folder Brian shared was not readable in this pass (sign-in required), so briefs, agreements and creative files are not yet reviewed.

## Short answer

Mostly yes, but the job for a platform shrinks again. The field guide shows a creator program that is already working and already has a system of record. The problems Brian names are concentration, record keeping, pipeline discipline and creative fatigue. None of those is solved by buying Trybe. One of them, fatigue, could be helped by a cheap volume lane that a Trybe-style marketplace is built for. So the pathway becomes: fix the operating system you have, run the signed packages, and test a platform as a third lane with a hard decision rule, not as the program's backbone.

## What the field guide establishes that the deep dive did not know

| Fact from the guide | Why it changes the picture |
|---|---|
| Creator and UGC ads took $420.7K of $1.03M Meta spend from 27 January to 26 October 2026, at $179 per add payment info against a $183 account average | This is not a pilot. It is a scaled second acquisition engine with nine months of data. The deep dive assumed a five-creator, $6K pilot |
| Whitelisted (partnership) ads: $289K spend at $173 per add payment info; brand-run UGC $131K at $193; brand statics $607K at $186 | Partnership ads are already the cheapest format in the account. The report's "run partnership ads" advice is already standard practice |
| 72% of creator spend ran on two people, Anna (scripted UGC contractor) and Krista (Dementia Success Path) | Concentration is the real risk. The need is more tested voices, not more coordination software |
| Winning videos fatigue after four to eight weeks; 13 of 25 funded concepts beat the average | Steady production of new hooks and cuts is a production problem. This is the one place a volume platform could add value |
| Every revenue-producing creator came through a warm path and completed a comped BetterBrain experience first; 15 cold emails in 2024 produced nothing | A marketplace of cold creators who have not been through the program runs directly against the rule that works. Trybe's pool skews to beginners chasing commission (practitioner evidence in the deep dive) |
| Deal shapes are three-Reel packages at $1,500 to $5,700 per Reel plus 30 days of whitelisting, via Plum Talent and direct; newsletter partners on $50 per referral or 20% through FirstPromoter | These are mid-tier influencer deals and affiliate deals, not $200 UGC jobs. Neither needs Trybe. Platform fee on flat payments would be 1.5% of roughly $70K in signed packages, about $1,050, for software that does not handle agency-negotiated contracts |
| Systems already in place: Notion (Partner and Creator Outreach database, 73 rows; Creator Ad Performance database; Influencers page), FirstPromoter, admin discount codes, #automated_signups, PostHog cross-check, Symetrics agency running whitelisting, FINN Partners on PR | The "system of record" question is answered. The guide's own complaint is that rows are incomplete (Kim's and Anna's terms, the Doctor creator's name, Danielle's release). That is a discipline fix inside Notion |
| Compliance already codified: FTC disclosure exhibit in every agreement, written releases plus HIPAA marketing authorization for testimonials, first name and age only, a Language we use / Language we avoid list, science check with Tommy Wood | Matches the deep dive's compliance criteria. The guide also flags that the top creator ad ("Nearly half of dementia cases are preventable", "first dementia prevention clinic covered by insurance") and the Plum brief's outcome statistics break those rules. A platform would not have caught either |
| Primary conversion is Meta add payment info (7-day click, 1-day view), with PostHog as the payment cross-check | Meta is still reporting a mid-funnel pixel event for a health advertiser, so the account is not on the strictest health data-source tier today. Trybe's "pay on Meta attribution" and ROAS-only API still do not report this event, so creator pay inside Trybe would have to be flat or percent of ad spend |
| Brian's own ask for week 4: "a view on whether a creator platform such as Tribe would add volume without losing the authentic approach that has worked for us" | He has framed it correctly. Volume is the only job on the table |

Public Ad Library check (28 October 2026): the brand page launched a large static and video refresh between 20 and 27 October; two mybrainhealthjourney partnership ads and one new Dementia Success Path partnership ad (27 October, a four-step first-person walkthrough naming the creator's own lab results and a supplement) are visible. No Trybe attribution parameters appear on BetterBrain ads. Details in `research_notes/Creator management platforms for BetterBrain/meta-ad-library-2026-10-28.md`.

## Revised pathway

Three lanes, two of which already exist.

1. **Paid social packages (exists).** Plum Talent creators, Krista, Ollie, Ben Rein. Three-Reel packages, warm path, comped experience, written approval, 30-day whitelisting. Keep in Notion plus the agreement template. No platform. The near-term work is the overdue items Brian lists: Ollie's reply, Krista's first Reel, the Plum signatures and creative calls, the Plum brief outcome-statistic conflict.
2. **Newsletter and affiliate partners (exists).** Annie Fenn, Barbie Boules, Mary Claire Haver on codes and FirstPromoter. This lane converts through email, not video. No platform.
3. **Volume lane (new, to test).** The job: a steady supply of new hooks, cuts and faces so the scaled campaign is not dependent on two people, and so winners can be refreshed every four to eight weeks. Two ways to run it, test one at a time:
   - **Extend Anna's model first.** Anna already films from the Creator Script Library at low cost and her brand-run and whitelisted concepts hold $159 to $172. Adding two or three more scripted contractors like her, paid flat per video, is the cheapest volume. Nothing needs a platform; Symetrics launches, Notion tracks.
   - **Then a 60-day Trybe test, bounded.** Invite 8 to 12 micro-creators (not the open marketplace feed), require the comped BetterBrain experience before filming (the 100% partnership code already exists), brief from the script library, pay a flat fee on approval plus 3 to 5% of ad spend with a per-creator cap, launch every approved video, measure against the $183 add payment info benchmark after two weeks of delivery. Trybe's cost is 1.25% of the ad spend on those ads or 1.5% of flat pay, so a $20K test costs about $250 in platform fees. Insense is the fallback if Trybe cannot run flat plus percent of spend without a Shopify order feed, at roughly $800 per month.

Decision rule for the volume lane: keep the platform only if, after 60 days, at least one of its concepts graduates to the scaled prospecting campaign (five or more add payment info events within 15% of the campaign cost) and the team's hours per approved video are lower than the Anna model. Otherwise drop it and add another scripted contractor.

## What not to do

- Do not move the Plum, Krista, Ollie or newsletter relationships into Trybe. The platform cannot hold agency-negotiated terms, Substack deliverables or quarterly FirstPromoter payouts, and the 12-month connected-account and non-circumvention clauses in its terms would then cover creators BetterBrain found itself.
- Do not let a platform replace the comped-experience gate. The guide's one hard-won rule is that creators speak after they have been through the program.
- Do not treat a platform as the compliance gate. Trybe's terms place all claim substantiation on the brand and forbid regulated data in the platform. The rule list in the guide and the science check with Tommy Wood stay as the gate, and the two live copy conflicts the guide flags should be fixed first.

## Still unverified

- Contents of the Google Drive folder (briefs, agreements, creative files, Marketing Foundations v1.2).
- Whether Trybe can pay creators flat plus percent of ad spend with no Shopify connection and report against the add payment info event rather than purchases. Demo question one.
- PostHog reconciliation of Meta-reported add payment info to real payments, which Brian notes was not done for the guide.
- Anna's and mybrainhealthjourney's actual terms, which the guide says are not recorded.
