<!-- Source: ~/Documents/AI-OS/projects/betterbrain/research/2026-10-29-trybe-cost-and-strategy-check.md -->

# Is Trybe the cheapest place to run the Pepperpong model, and does the model fit BetterBrain?

Research note, 29 October 2026. Builds on the 28 October platform report and reconciliation. Fresh sources checked today: Socialync's Trybe comparison (prices checked 23 October 2026), HiveHQ's Trybe playbook (15 October 2026), Trybe homepage FAQ. Purpose: check Annabel's working assumptions, including the ones that come from Pepperpong's experience, before the Brian message and the creator deck.

## The model being tested

Pepperpong's setup: creators film ads, the brand runs them as Meta partnership ads, and the creator earns 10% of whatever Meta spends on their ad. Strategy lineage is Comfrt's "thousands of creators, pay on performance, test constantly" approach ([Comfrt reel](https://www.instagram.com/reel/DLgYGpqNbVy/)).

## Assumption 1: Trybe is the cheapest platform for this. **Confirmed.**

Platform fee on a $20,000 monthly test, creators paid 10% of spend ($2,000):

| Platform | Fee model | Monthly cost | Runs % of ad spend pay automatically? |
|---|---|---:|---|
| **Trybe** | 1.25% of ad spend, no plan, no seats | **$250** | Yes |
| Socialync | Same 1.25% on ads deals | $250 | Yes, but opens 1 November 2026, no track record |
| GRIN Starter | $200/mo + 10% of creator pay | $400 | No, and cannot launch ads |
| Influee | $229 to $999/mo + 10% of creator pay | $429 to $1,199 | No, flat jobs; Starter capped at 10 collabs a month |
| JoinBrands | $99 to $499/mo + 15% to 8% of creator pay | $399 to $659 | No, flat jobs |
| Insense | $500/mo billed quarterly + 10% of creator pay | $700 | No, flat jobs |
| SideShift | $299 to $999/mo | $299 to $999 | No, organic-first |
| minisocial | $3,000 per 10 creators | about $3,000 | No, managed batch |
| Meta native, no platform | $0 | $0 plus staff time | No. BetterBrain calculates and pays 10% itself |

Sources: [Socialync on Trybe](https://www.socialync.io/ugc-alternatives/trybe), [jointrybe.com](https://jointrybe.com/), [Insense pricing](https://insense.pro/pricing), [GRIN pricing](https://grin.co/pricing/), [Influee pricing](https://influee.co/pricing), [JoinBrands pricing](https://joinbrands.com/pricing/), [SideShift plans](https://sideshift.app/plans/brands), [minisocial](https://www.minisocial.com). Note that a competitor (Socialync) concedes Trybe is cheaper or equal on every fee line.

The stronger point is not price. Trybe is one of only two platforms built to pay creators a percent of ad spend automatically, and the other one has not launched. Everything else pays per video, so the Pepperpong model would have to be bolted on by hand.

At current BetterBrain creator spend (about $83K in October) the fee would be about $1,000 a month. Still small next to creator pay and ad spend.

## Assumption 2: Trybe keeps the payment relationship off Annabel. **Confirmed, with two strings.**

Trybe acts as payment facilitator: it charges BetterBrain's card, pays creators through Stripe Connect, collects W-9s, and needs no prefunding ([Socialync summary of Trybe terms](https://www.socialync.io/ugc-alternatives/trybe)). Creators never invoice BetterBrain or a person.

Strings: every ad account used stays connected for 12 months after a campaign, and a 12-month non-circumvention clause covers creators met on Trybe ([Trybe Brand Terms](https://jointrybe.com/brand/terms-of-service)). Do not route existing partners (Krista, Plum creators, Ollie) through Trybe, or they fall under that clause.

## Assumption 3: Creators can earn $5K to $20K a month with BetterBrain. **Not at today's spend.**

At 10% of spend, a creator earning $5K needs $50K a month of spend on their ads; $20K needs $200K. BetterBrain's entire creator budget was about $83K in October ([Brian's field guide](../research_notes/Creator%20management%20platforms%20for%20BetterBrain/brian-onboarding-guide-2026-10-27.md)), so all creators combined would split about $8,300. Total Meta spend is about $180K a month.

Real Trybe programs are top heavy: one agency's day-40 account had 184 creators and $13,000 paid out, with one creator earning $6,000 and a long tail earning almost nothing ([Phil Kiel](https://x.com/PhilKiel/status/2107551154129232271)). Trybe's own co-founder says a brand should be doing at least six figures a month in Meta revenue before creators earn enough to care ([Elevator Talks, 31 July 2026](https://www.youtube.com/watch?v=6ei4p6f8DtM)). BetterBrain clears that bar. It does not clear the bar for promising $5K to $20K to many people.

Deck implication: pitch the honest version. "Top creators can earn thousands a month, uncapped, because winners get scaled," plus the real monthly spend figure if Brian approves sharing it. A flat fee per approved video helps recruit good people (practitioners say $200 flat alone struggles to attract anyone good).

## Where Pepperpong and BetterBrain differ

| | Pepperpong | BetterBrain | So what |
|---|---|---|---|
| What is sold | Physical game, Shopify | Insurance-covered brain health program, no store | Trybe's sales attribution is Shopify based. BetterBrain must pay on % of ad spend (the Pepperpong model already does this, so fine) |
| Claims risk | Low | High: FTC health claims, HIPAA for member stories, Meta health ad rules | Trybe does not review claims. BetterBrain needs a banned-phrases list in the brief and a review step before launch |
| Who can make the content | Anyone who plays the game | Ideally people who went through the program | Brian's guide: every creator who produced revenue did the comped BetterBrain experience first |
| Downside of % of spend | Pays even when an ad does not convert ([HiveHQ](https://www.hivehq.ai/blog/trybe-playbook)) | Same | Cap monthly spend per new creator until an ad proves itself |

Also worth knowing: Rythm Health, #1 on Trybe, is a health company paying 10% of spend, which is a useful precedent. But its Head of Growth co-founded Trybe ([LinkedIn](https://www.linkedin.com/in/jeremykaminsky)), so its result is not an arm's-length proof.

## Bottom line

The strategy is sound and Trybe is the right rail for it: cheapest, purpose-built for percent-of-spend pay, and it handles creator payments. The two things to fix are the earnings promise in the deck (match it to real spend) and the health-specific guardrails (claims list, comped experience, HIPAA authorization for members). This is consistent with the 28 October recommendation to run Trybe as a bounded volume lane alongside the existing creator deals, not as a replacement for them.
