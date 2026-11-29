<!-- Source: ~/Documents/ChatGPT/BetterBrain/Better Brain Information/03 Session checkpoints/2026-09-20-1857-betterbrain-pitch-deck-critique.md -->

---
date: 2026-09-20
time: "18:57"
project: betterbrain
status: paused
next-session: Annabel fills the ad example slide (slide 7) in betterbrain-trybe-explainer.pptx. Decide whether the cut evidence and measurement slides go back in.
---

# Session: BetterBrain pitch deck critique and rewrite

## What we worked on

- Read the live Google Slides deck "BetterBrain — Creator Growth Proposal for Brian" (10 slides) and critiqued it against the existing research folder.
- Compared the deck to `briefs/2026-09-19/brian-brief.md` and found the deck is a weaker derivative of the brief.
- Wrote replacement slide copy at `projects/betterbrain/briefs/2026-09-20/deck-copy-v2.md`.

## Decisions made

- The deck's budget slide is wrong and must be replaced with the brief's flat-payment model: 5 creators x 3 videos x $200 = $3,000 creator pay, Trybe at 1.5% of creator earnings = $45, $3,000 Meta test budget. The deck's $500 creator total (10% of ad spend) implies about $21 per video and is not credible.
- Restore the three Trybe case studies from the brief and cut the WorkMagic Snapchat "+12% incremental ROAS" stat, which is off-platform, vendor-reported, and absent from the research folder.
- Emily / Em.NightShift.Life (about 90 live Rythm ads, all 89 extracted links carrying Trybe parameters) becomes its own slide. It is the strongest evidence available and was missing from the deck.
- Add the bottleneck slide (no content management platform, not enough people) as the reason BetterBrain cannot simply brief more ads. This answers the obvious objection and is the reason to hire Annabel.
- Lead with the volume gap, not with Meta's ad-matching mechanics. Brian knows how Meta serves ads.
- The deck must name Annabel's scope and fee and end with an explicit ask. The current version does neither and ends on the fragment "Growth strategy will change."
- Success measure is fully loaded cost per qualified member start, with a stated stop condition at week 4.

## Open questions

- What does BetterBrain currently pay per ad, and how many ads does it produce per month? Needed for the cost per ad comparison, which is the strongest argument in the deck.
- What is Annabel's engagement scope and fee? The deck currently hides that she is being paid at all.
- Does Trybe's attribution work for an insurance-based coaching funnel? Trybe's advertised attribution is Shopify-based and non-Shopify support is unverified. This matters more if the ad-performance commission basis is used.
- Which Meta article does the deck's "dense tokenization" slide cite? The brief cites the December 2024 Andromeda engineering post; the deck says August 2026. Confirm which is correct.
- Flat creator payments or ad-performance commissions? The brief and the deck assume different models, and the choice changes the monthly budget by several thousand dollars.

## Next steps

- Annabel fills the bracketed values in deck-copy-v2.
- Rebuild the Slides deck against the new copy. Fix the black placeholder box on the competitor ads slide and the corner numbering, which skips 04.
- Build the "ad skill example" slide with one real creator ad next to one current BetterBrain ad. It is currently an empty placeholder and is the most persuasive slide available.


---

## Update, 19:15: reframed from proposal to explainer, deck built

Annabel is **not employed by BetterBrain**. The deck is an audition, not a
proposal. Everything that asked for something was cut: the pilot, the budget
approval, her fee, the kill criterion and the ask slide.

She also cut most caveats and two whole slides. Removed on her instruction: the
Emily / Trybe-parameter mechanism slide, the measurement slide, the Meta Ad
Library source line, the "not promised sales lifts" qualifier, the Shopify
attribution warning, and the "no seats, no contracts" pricing line. All of it is
preserved at the bottom of `deck-copy-v4-final.md` under "Cut on Annabel's
instruction" in case any is wanted back.

Flagged once and not re-argued: cutting the Emily slide removes the only evidence
that Trybe works in BetterBrain's category, so the deck now shows a gap, an
algorithm, a tool and a price with nothing demonstrating it has worked for anyone.

**Built** `projects/betterbrain/output/betterbrain-trybe-explainer.pptx`, 7 slides,
from `~/Desktop/BetterBrain-Editorial-Template.pptx` so it uses her own design
system. New file; the Google Slides deck was never modified. Slide 2 has a real
linear-scale bar chart drawn in python-pptx. Corner numbering runs 01 to 06 with
no gap, fixing the skipped 04 in the original.

Verified structurally only: text presence, bounds and a fit estimate on every box,
zero overflows. **Not verified visually.** LibreOffice is not installed on this
machine, so the pptx was never rendered. Annabel should open it once before
trusting the layout.

Voice note that mattered: Annabel called the first draft "pretty AI-generated."
The tells were fragments for emphasis, triads, and the "X is not Y, it is Z"
construction. Her actual register is longer declaratives, colons before lists,
qualifiers inside the sentence, and no contractions. Pull sentences from her own
brief rather than writing new ones.
