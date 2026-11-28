# BetterBrain Meta campaign structure — plan modeled on Pepper Pong

Drafted 10 Nov 2026. Based on a read-only walk of Pepper Pong's live Meta Ads Manager (account 5382301595183302, last 30 days), the PP media buyer's answers to Annabel's questions, and Brian's stated BetterBrain targets. Nothing in either account was created or changed.

---

## Part 1 — What Pepper Pong actually runs (observed)

PP spends ~$350K/30d across ~7 active campaigns (60 total campaigns in the account; the rest are paused/historical). The structure is **not one campaign per creator**. Creators are separated at the **ad set** level inside a single testing campaign; winners are pooled across creators in CBO scaling campaigns segmented by delivery type.

### Active campaigns (last 30 days)

| Campaign | Budget type | Daily budget | Spend (30d) | Purchases | Cost/purchase |
|---|---|---|---|---|---|
| Testing_Trybe_CC | **ABO** (ad-set budgets) | per ad set | $8,892 | 152 | $58.50 |
| Scaling_Fresh_CC | CBO | $2,000 | $1,033 | 7 | ramping |
| Scaling_Brand Page_CC | CBO | $3,945 | $77,283 | 1,501 | $51.49 |
| Scaling_Partner Page_CC | CBO | $4,025 | $83,634 | 1,520 | $55.02 |
| Scaling_WTF_Creators | CBO | $3,950 | $57,459 | 951 | $60.42 |
| Evergreen_Scaling_CC_Creator | CBO | $5,954 | $90,759 | 1,582 | $57.37 |
| Scaling_Creator Whitelisting_CBO | CBO | $2,655 | $31,470 | 529 | $59.49 |

Notes: `_CC` = creator content. Testing uses **7-day click** attribution only (clean reads); scaling uses **7-day click + 1-day view + 1-day engagement** (looser, captures more). Testing is only ~2.5% of total spend at PP's scale.

### Testing layer (one campaign, ABO)
- **Testing_Trybe_CC** holds **13 ad sets, one per creator**, named `CreatorName | LP:E1` (LP = landing page/offer; E1 is one offer variant).
- Each creator ad set runs **$100–$150/day** of its own budget (ABO, "not shared"). Observed: TiffanyLeann $100, ShelbySchaefer $150, MaxMcCollins $150, VinceFortea $100, AndrewSilveira $150, LoganRobbins $100, ConorMaguire $100.
- Inside a creator's ad set sit **that creator's videos**, named `VID_CreatorName_MMDDYY_LP:E1_<hash>`. Shelby's ad set held 2 videos (one at $1,076 spend, one just launched at $3). New approved videos are added as new ads into the same creator ad set, which keeps the ad set's learning.

### Scaling layer (multiple CBO campaigns)
- Winners are **pooled across creators**. Example: Scaling_Creator Whitelisting_CBO = **1 ad set ("Whitelisted Winners") holding 28 winning videos** from MaxMcCollins, AndrewSilveira, LaytonBurk, JustinJumaWyatt, KyleEgloff, ConorMaguire, ShelbySchaefer and others. CBO lets Meta decide which winners get spend.
- Scaling is split into several campaigns by **delivery type / lifecycle**, not by creator: Fresh (new winners ramping) → Evergreen (proven) → Brand Page / Partner Page / Whitelisting (where/how the ad is served). PP runs 6 scaling campaigns only because of its scale and 75-creator roster.

### Principles that transfer
1. One testing campaign, **one ad set per creator** (ABO) for clean, comparable reads.
2. Scaling is **CBO, winners pooled** — Meta allocates spend to the best videos.
3. Winners **graduate**: testing ad → Fresh → Evergreen/segmented scaling.
4. Consistent naming: ad sets `Creator | LP:offer`; ads `VID_Creator_MMDDYY_LP:offer_hash`.
5. Segment scaling only when volume forces it.

---

## Part 2 — Proposed BetterBrain structure (7 creators)

Start deliberately smaller than PP and grow into the same shape. BB's cost per conversion (~$150–190 per payment-method addition) is **~3x PP's** (~$50–60), so each test needs more spend to reach a verdict — budget for fewer simultaneous tests, not more.

### Testing — 1 campaign, ABO
- **Campaign:** `Testing_Trybe_CC` — objective Sales, optimizing for the payment-method-addition event, landing on the insurance page. Attribution: **7-day click** (matches Brian's reporting, cleanest read).
- **Ad sets: one per creator**, `CreatorName | LP:Insurance` → 7 ad sets.
- **Budget per ad set:** start **$75–$100/day**. That reaches Brian's ~$500 early-kill point in ~5–7 days and the ~$1,500–2,000 "confirmed winner" point in ~2–3 weeks. 7 creators × ~$85/day ≈ **$600/day (~$18K/mo)** of testing — inside the current creator-ad budget.
- **Ads inside each ad set:** that creator's videos, `VID_Creator_MMDDYY_LP_hash`. Add newly approved videos into the same creator ad set.
- **Stagger if budget is tight:** because BB's CPA is high, running all 7 creators at once may spread spend too thin to get clean reads. If so, run 4–5 creator ad sets live at a time and rotate.

### Scaling — start with 1 CBO campaign
- **Campaign:** `Scaling_Winners_CBO` — CBO, one "Winners" ad set pooling the graduated winning videos across all creators. Attribution 7-day click + 1-day view.
- **Budget:** start the CBO daily budget around the combined spend the winners earned in testing, then raise ~20–30% every 2–3 days while CPA holds.
- **Grow into PP's shape only as volume justifies it:** once there are enough winners, add `Scaling_Fresh_CC` (ramp new winners before they hit the main campaign), then segment (Evergreen, Partner/Whitelisting). At 7 creators, 1 scaling campaign (optionally + a Fresh holding campaign) is enough. Do not build 6 scaling campaigns yet.

### Per-creator campaigns?
No — mirror PP. Keep creators separate at the **ad set** level in testing; pool them in scaling. The media buyer's one nuance: a creator who floods volume (≥4 videos every other day) can later earn a dedicated testing campaign; a low-volume creator's videos can share a mixed ad set. For BB's 7 creators starting out, one ad set per creator is the right default; revisit only if one creator's volume dominates.

---

## Part 3 — When to scale, when to kill (Brian's thresholds)

**Promote a video from testing → scaling when, after ≥7 days and ≥10 payment-method additions (≈$1,500–2,000 spend):**
- cost per payment-method addition ≤ **$200**, AND
- cost per eligible person ≤ **$50**.

**Hold in testing (same budget)** when cost per payment-method addition is **$150–$190**.

**Kill a video** at ~**$500 spend with 0 eligible persons**. Kill earlier for obviously weak creative (poor 3-sec view rate / link CTR vs account average).

**How to promote:** duplicate the winning ad into `Scaling_Winners_CBO` and leave the testing ad set running (keeps the creator's ad set learning and open for their next videos). PP's winners carry the same `VID_…` ad object into the scaling ad set.

PP's equivalent bar for reference: ROAS > 2.5 and low CPA to enter scaling; hit rate ~4.3% of launched videos reach scaling (goal 5%). BB uses Brian's event-based thresholds instead of ROAS because of the health funnel.

---

## Part 4 — Launch cadence (from the PP media buyer)

- Launch tests on a fixed cadence with a gap, so ads accumulate enough spend to judge before the next batch. PP: launch Mon, skip Tue, launch more Wed. **For BB: pick 2 launch days/week (e.g. Mon + Thu).**
- Let a new test run ~2–3 days before judging; mixed/low-volume ad sets usually have enough data in 2–4 days depending on how fast Meta spends.
- **Review every other day** against the kill/scale thresholds above.
- Keep testing at a **ceiling of ~20% of account budget** once scaling is established (80/20). Early on BB's testing share will be higher while the winner pool is built — that's expected.

---

## Part 5 — Creator compensation (% of ad spend)

**% of spend is fine and standard.** The PP media buyer confirmed most top Trybe brands pay a % of spend (~40% of the top 100 do; the rest pay % of revenue). HIPAA makes % of spend the clean choice for BB since pay can't be tied to attributed health conversions/revenue. Trybe takes 1.25% of spend on top.

**Will it reduce what creators make?** Not inherently — it depends on the rate you set. The media buyer suggests ~**10% of spend**; Annabel's prior plan was 7–10%. Watch the math so the rate stays competitive:
- At a ~2x ROAS, revenue ≈ 2× spend, so **10% of spend ≈ 5% of revenue**, and 10% of *revenue* ≈ 20% of spend. A % of spend rate is a smaller, more predictable payout than the same % of revenue — good for the company's cost control, but set the rate high enough that creators still find BB worth their time.
- Benchmark the rate against other Trybe brands on **Trybe Daily** before locking it (see what % of spend top brands run; Rythm is the top payer for comparison).

**You don't need to pay creators differently by campaign structure.** Because pay = % of spend and CBO lets Meta choose which videos get spend, creators who make many high-quality videos naturally earn more. A creator with 3 videos in a pooled ad set may get little spend while another takes most — that's Meta optimizing, and the % of spend model handles it automatically. No per-creator or per-campaign comp tiers needed.

---

## Part 6 — Trybe → Meta launch flow

Approving on Trybe does **not** auto-create a Meta draft. At PP, approval happens in Trybe, then an every-other-day automation: pulls approved-but-not-launched videos → downloads them → transcribes + extracts frames → runs a **QA/compliance check** (it has caught false review counts like "10,000 reviews" and old/wrong offers in pop-ups) → flags issues back to Emily for creator fixes → launches to Meta.

Important: PP launches through a **custom Facebook App + API, not the Facebook MCP** — the media buyer warns the Facebook MCP has gotten accounts banned. Annabel's dad offered to help set up the Facebook App/API.

**For BetterBrain:**
- Start manual: download approved videos from Trybe, QA each one, upload into the correct creator ad set in `Testing_Trybe_CC`.
- The **QA step matters more for BB than PP** — health claims carry FTC/HIPAA risk. Check every video against BB's `meta-asset-guidelines` and `ftc-risk-ads-webpages-emails` docs: no disease/treatment claims, no false stats, correct current offer. Flag fixes to the creator via Emily before launch.
- Automate later with a custom Facebook App (dad can help), replicating the download → transcribe → frame-extract → QA → launch loop.

---

## Part 7 — Open items to confirm

- Total monthly testing + scaling budget Brian will commit now (current: ~47% of ~$83K Meta → creator ads; target 50–70%+). Decides how many creators test simultaneously.
- Final creator comp rate (benchmark on Trybe Daily first); confirm 1.25% Trybe fee is on top.
- Confirm the primary optimization event (payment-method addition) and that creator ads start on the insurance landing page.
- Whether to stagger the 7 creators or run all at once given BB's higher CPA.
- Get the resource list the media buyer is compiling (+ Phil's recommendations), and take him up on joining his media-buying calls.
