# Trybe + Meta audit — 19 Nov 2026

Live walk of the BetterBrain Trybe brand account and Meta Ads Manager (act 683314079882811), done with Annabel signed in. Why Trybe's spend number looks wrong, why creators show $0, and what to change.

## How Trybe's "ad spend" number actually works

- Trybe reads the connected Meta ad account and counts **only ads whose ad name ends in `trybe=<submission ID>`** — the suffix Trybe appends when an ad is launched through Trybe's Build Ads. Set in Ads → Settings → Naming conventions ("Every ad name ends with trybe=<submission ID> so Trybe can match Meta performance back to the submission").
- No pixel, no website, no UTM involved in spend matching. (Tracking params trybeid/utm are only added to landing URLs of Trybe-built ads; with no Trybe Pixel installed nothing flows back from the site.)
- Consequence: **Trybe sees $79.10 of spend (30d)** — the 6 live ads launched 11/18 via Trybe (Stephanie Fankhauser ~$73.5, Aisha Owens ~$5.6) in ad set `Event-B-Insurance-Testing-Adv+Audience-trybe-Video-launch_11/19/26` ($600/day, inside campaign `Adv+-Sales-INSURANCE_Testing-Eligible-3/27/26`).
- Meanwhile Meta spent **~$158K in the same 30 days** (~$105K on active campaigns: Event-C prospecting $55.3K, the Testing-Eligible campaign itself $31.1K, Prospecting-Longevity $14K, SupplementReview $4.7K). None of it carries the trybe= suffix, so Trybe — and creator pay — sees none of it.
- 12 "ads" show in Trybe but 6 are stuck **"Syncing / Just created"** — duplicates from a second launch attempt; clean these up.
- Ad-name search in Meta confirms no manually-launched ads named for Trybe creators (e.g., only 3 "Fankhauser" ads exist, all Trybe-launched). Manual creator-style ads are internal content (video_Anna_*, Static_Insurance_*, etc.).

## Why creators show $0 earned

- Program **BetterBrain Creators**: pays **10% of ad spend**, weekly, media type Both, **no cap** (toggle off), no floor; 17 creators, 16 submissions 30d, 10 approved; Finance shows $0 upcoming payouts.
- 10% × $79.10 ≈ $8 accrued so far — effectively nothing. The money is spending in Meta; it just isn't attributable to creators under Trybe's naming rule.
- Only Stephanie + Aisha have live Trybe ads. **Kelly Effner has 3 approved submissions never launched** — approved-but-unlaunched = unpaid forever under % of spend.

## Settings found that need decisions/fixes

1. **Trybe Pixel "Pending setup"** on betterbrain.com (created 11/3, no data received). HIPAA stance = no website connection, and Trybe offers no BAA → **disconnect it; do not do the DNS step.** Pay-on-ad-spend doesn't need it.
2. **Products: Not set** (0 of Free / Blueprint / Brain Health Coaching assigned) — program setup 83%.
3. Program is **Discoverable + inquiries on** (Discovery queue 9+). The Oct 31 plan was bounded/invite-only — decide deliberately.
4. **No flat floor** for first videos and **no per-video cap** — the Oct 31 plan had a floor for the first 3 videos + $500 cap until proven.
5. **0 Angles** configured (brief PDF is attached).
6. Trybe ads were launched into the legacy Adv+ campaign (95 ad sets, "multiple attribution settings" warning), one pooled ad set for 2 creators — not the planned dedicated `Testing_Trybe_CC` ABO structure (one ad set per creator).

## Rythm comparison (health brand, same constraint)

Rythm Health's creator program (public pages, Nov 2026): **10% commission on all ad spend on your videos** + free product subscription ($1,200/yr value) + **$50 per first-time use of the creator's unique discount code**; minimum 1 edited video + 1 image per month. Nello (another Trybe brand) publishes a written definition of "qualifying ad spend" (gross Meta spend on ads built from your content; excludes fees/other platforms).

Takeaway: BB's 10%-of-spend rate matches the top payer. The gap is execution, not the rate: route the spend through Trybe-named ads, add a non-PHI code bounty (code counts live in BB's CRM, only aggregate counts shared), and publish a written "what counts as qualifying spend" doc.

## Action list

1. **Route creator spend through Trybe**: launch every approved submission via Trybe Build Ads (or rename an existing creator ad to carry its `trybe=<submission ID>` suffix — test on one ad and confirm Trybe picks up its spend). Launch Kelly Effner's 3 approved videos.
2. Delete/relaunch the 6 stuck "Syncing" duplicate ads.
3. Disconnect the pending Trybe Pixel; keep no store/website connection (HIPAA).
4. Assign Products; add Angles; decide Discoverable vs invite-only.
5. Re-add the plan's floor (first 3 videos) and per-video cap; write the creator-facing payout definition (10% of gross Meta spend on ads built from your content, weekly, Trybe's 1.25% fee paid by BB on top).
6. Move Trybe testing into its own campaign per the 10 Nov plan (ABO, one ad set per creator) for clean reads and clean attribution settings.
7. Optional, Rythm-style: $50 first-use unique-code bounty tracked in BB's systems; aggregate counts only.
