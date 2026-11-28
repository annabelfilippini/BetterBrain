<!-- Source: ~/Documents/AI-OS/projects/betterbrain/research_notes/Creator management platforms for BetterBrain/trybe.md -->

# Trybe (jointrybe.com) fact file, as of 28 October 2026

Scope note: this covers Trybe Tech, Inc. (jointrybe.com, "Trybe UGC", creator app "Trybe Creators"), founded 2025, Austin TX address. Several unrelated companies share the name and pollute search results: Trybe (try.be, London spa/leisure software, raised a $30M Series A from Five Elms in Jan 2026), TRIBE (tribegroup.co, influencer platform), Trybe (betrybe.com, Brazilian tech school), The Trybe agency (thetrybe.agency, has a Trustpilot page), and trybe.fit. None of those facts belong to Trybe UGC. The Crunchbase and Tracxn hits returned by search ("Ricky Daniels, Steve Porter, Will Taylor-Jackson" founders; "$40.7M over 2 rounds") are for the spa software company, not this one. — [Socialync name check](https://www.socialync.io/ugc-alternatives/trybe); [FinSMEs on the spa company](https://www.finsmes.com/2026/01/trybe-raises-30m-in-series-a-funding.html)

Labelling convention used below: [Vendor] = Trybe's own site, terms, app listings, staff or founder posts. [Customer] = a Trybe customer describing their own program. [Competitor] = a rival platform's comparison page. [Independent] = reviews, Reddit, app store reviewers, third-party analysts.

## Key question 1: Exact current feature set

### Takeaway
Trybe is a self-serve "creator program" platform: creators join a brand's program (by request or invite), submit videos against a brief, the brand approves/revises/rejects in a queue, then launches approved videos as whitelisted Meta Partnership Ads (and, since October 2026, TikTok and AppLovin ads) from its own connected ad account, with creator pay (commission on sales, % of ad spend, flat fees, retainers, bonuses) calculated and paid automatically via Stripe. Attribution is built-in server-side last-click (Shopify order level) or, optionally, Meta's own attribution. There is a Brand API (gated, must be enabled by Trybe) and an MCP server as of October 2026.

### Cited Findings

Core workflow and modules (vendor homepage, October 2026):
- Positioning line: "The operating system for starting and scaling creator programs." Trybe "streamlines everything from content submissions to whitelisting, ad building, payouts, performance analytics, and more." [Vendor] — [jointrybe.com](https://jointrybe.com/)
- Three-step model on homepage: (1) "Creators join brands... in one tap", (2) "Brands run creator submissions as Meta ads — at scale, in minutes", (3) "Performance based earnings. Payouts on auto-pilot." [Vendor] — [jointrybe.com](https://jointrybe.com/)
- Feature tiles on homepage: "Creative management at scale: Submissions, revisions, and angles organized in one workspace"; "Whitelisting and ad launching: Push approved UGC to Meta as whitelisted ads in seconds"; "Creator and product leaderboards"; "Built-in sample requests: Send seeded product to creators without leaving Trybe"; "Shopify integration: Sync products, orders, and inventory directly from Shopify"; "Auto payouts and smart contracts: Commission rules execute automatically"; "Server-side attribution, built in: Track conversions at the order level with last-click server-side attribution"; "AI angle and persona tagging: Every submission auto-tagged by angle, persona, and creative DNA"; "Spot and scale winners... unlimited syncing of ad performance data"; "Creator earning notifications"; "Built-in chats and channels: Talk to creators 1:1 or in channels — no Slack, no email threads." [Vendor] — [jointrybe.com](https://jointrybe.com/)
- FAQ: "connect Meta and launch whitelisted / Partnership Ads from any approved submission in one click... Brands launch 100+ ads in fewer than 10 clicks on Trybe." [Vendor] — [jointrybe.com](https://jointrybe.com/)
- Example tile text shows a "Smart Retainer" concept: "$3,000 GMV $250 Smart Retainer" alongside a "$640" payout. [Vendor] — [jointrybe.com](https://jointrybe.com/)

Creator discovery / marketplace:
- Creator app description: "Discover Brand Partnerships. Browse and connect with brands looking for authentic user-generated content... no cold outreach required." Also "Submit Content Seamlessly... Manage revisions, track submission status"; "Track Earnings in Real Time"; "Get Actionable Feedback... direct feedback from brands on every submission"; "Chat Directly with Brands"; "Content Analytics"; "Share Your Portfolio." [Vendor] — [App Store listing](https://apps.apple.com/us/app/trybe-creators/id6759299465)
- Brands can invite creators from a "Discovery feed" or creators request to join a program; Trybe reads followers, engagement and audience demographics from connected social accounts but says "followers don't matter on Trybe." [Competitor summary of vendor pages] — [Socialync](https://www.socialync.io/ugc-alternatives/trybe)
- Creator Terms: creators "may be required to connect one or more third-party social media accounts (e.g., Instagram, TikTok, YouTube)" and Trybe displays "follower counts, engagement metrics, and audience demographics" to brands. [Vendor] — [Creator Terms](https://jointrybe.com/creator/terms-of-service)
- Co-founder Lukas Pakter says his own brand gets "like 400 pending requests to work with us a day" from Trybe creators, but he does not accept creators off Trybe's marketplace; he recruits via TikTok Shop and his Discord. [Vendor founder, podcast Jul 2026] — [Elevator Talks YouTube](https://www.youtube.com/watch?v=6ei4p6f8DtM)
- An App Store reviewer notes a "sample score" visible to brands (e.g. "2/8 approval score" when 8 samples received but 2 videos delivered), and Trybe replied it is "rethinking how that's calculated." [Independent + vendor reply, Sep 2026] — [App Store reviews](https://apps.apple.com/us/app/trybe-creators/id6759299465)

Briefs, submissions, revisions, messaging:
- Brand Terms define "Campaign Brief" (specifications, content guidelines, creative requirements) and "Campaign Details" (compensation structure, Commission Rate, attribution rules, content usage scope). Acceptance = clicking "Accept/Approve" or using the content anywhere. Rejection = no license, no payment "unless otherwise specified in the Campaign Details, e.g., for revision-based partial compensation." If a review period is set, unreviewed submissions lapse. [Vendor] — [Brand Terms, eff. Aug 8 2026](https://jointrybe.com/brand/terms-of-service)
- Revisions: "A Brand may request reasonable revisions... Creator is not obligated to make revisions that materially deviate from the original Campaign Brief. If the Campaign Details specify a maximum number of revision rounds, additional revisions beyond that number may be subject to additional compensation." [Vendor] — [Creator Terms, eff. Feb 20 2026](https://jointrybe.com/creator/terms-of-service)
- All campaign communication must happen inside Trybe ("Brand will conduct all communications regarding a Campaign within Trybe's platform"). [Vendor] — [Brand Terms](https://jointrybe.com/brand/terms-of-service)
- Revision limits and turnaround are "not published." [Competitor] — [Ad Army comparison, Oct 14 2026](https://adarmy.app/blog/ad-army-vs-trybe)

Rights / usage licensing (from the terms):
- Pre-acceptance: brand has only an internal review license; cannot export content without a valid payment method on file. Post-payment: "non-exclusive, worldwide, royalty-free, fully paid, transferable, and sublicensable license to use the Creator Content solely (a) for the Campaign and related marketing (regardless of marketing channel); (b) within the usage scope specified in the Campaign Details." [Vendor] — [Brand Terms](https://jointrybe.com/brand/terms-of-service)
- Flat Fee Program content: license is "perpetual and irrevocable" after full payment unless the Campaign Details limit it. Commission Program content: license is conditioned on ongoing commission payments; if delinquent 14 days after notice, license can be suspended and live ads must be pulled within 5 business days. [Vendor] — [Brand Terms](https://jointrybe.com/brand/terms-of-service)
- Creators retain ownership and a perpetual portfolio license; creators waive moral rights. [Vendor] — [Creator Terms](https://jointrybe.com/creator/terms-of-service)
- Terms 2.3(k): users may not "input sensitive personal information or other regulated data not expressly permitted by Trybe." [Vendor] — [Brand Terms](https://jointrybe.com/brand/terms-of-service)

Meta Partnership Ads / whitelisting:
- Homepage: "Push approved UGC to Meta as whitelisted ads in seconds." FAQ: "connect Meta and launch whitelisted / Partnership Ads from any approved submission in one click." [Vendor] — [jointrybe.com](https://jointrybe.com/)
- Head of Paid Media David Parrottino's brand walkthrough (Sep 22 2026) covers "How to launch whitelisted Meta Partnership Ads — 100+ ads in fewer than 10 clicks" and "Why whitelisted creator ads get cheaper CPMs than the same video on your brand page." [Vendor staff] — [YouTube description via VideoHighlight](https://videohighlight.com/v/J_aA4MV-aj4)
- Creator-side: a popular Reddit thread's top advice is "Approve the Partnership Ads request ASAP." [Independent, search snippet only] — [r/UGCcreators "IF YOU USE TRYBE"](https://www.reddit.com/r/UGCcreators/comments/1vetdbf/if_you_use_trybe/)
- Pakter: "every creator is whitelisted. If you don't whitelist with your creators, you'll cap out your ad account... We probably have like 40,000 ads that have been uploaded total. And maybe like a thousand of them are on the actual host account." [Vendor founder] — [Elevator Talks YouTube](https://www.youtube.com/watch?v=6ei4p6f8DtM)

TikTok and AppLovin:
- LinkedIn company post (approx. Oct 22 2026): Trybe "now runs ads on TikTok and AppLovin, not just Meta." [Vendor] — [Trybe LinkedIn](https://www.linkedin.com/company/trybeugc)
- Co-founder/CRO Dylan Harari post (approx. early Oct 2026): "Just as you'd use Trybe to run creator videos on META? You can now do it on TikTok and AppLovin." Commenters asked about UK/EU availability and AppLovin connector setup; no visible answers. [Vendor] — [Harari LinkedIn post](https://www.linkedin.com/posts/dylanharari_were-evolving-trybe-creators-have-been-activity-7512946916004057088-ecHY)
- Brand Terms list "Meta Ads Manager, TikTok Ads Manager" as examples of Connected Ad Accounts. [Vendor] — [Brand Terms](https://jointrybe.com/brand/terms-of-service)
- Third-party API connector documentation describes creator performance "across Meta, TikTok and AppLovin." [Independent, built on Trybe's Brand API] — [AnythingMCP Trybe connector guide, Oct 24 2026](https://anythingmcp.com/guides/trybe-to-mcp)
- Pakter on X: "WE'RE GIVING OUT MILLIONS IN FREE @AppLovin AD CREDITS EVERY MONTH ON jointrybe.com." [Vendor founder, X profile snippet; post not fetched] — [x.com/LukasPakter](https://x.com/LukasPakter)
- Socialync (Oct 23 2026) notes Trybe's FAQ still describes only Meta launches and that Trybe does not do TikTok Spark Ads in the way Socialync does. [Competitor] — [Socialync](https://www.socialync.io/ugc-alternatives/trybe)
- Hubfluence (Sep 30 2026): "It is not a TikTok Shop tool... No TikTok Shop affiliate outreach... No DM sequences." [Competitor] — [Hubfluence review](https://www.hubfluence.io/blog/trybe-review-alternative)

Payout structures supported:
- FAQ: "Trybe handles automated commissions, smart retainers, bonuses, and one-off payments — all powered by Stripe and supporting 170+ countries." Fee schedule names three pay types: "Sales based commissions (% of GMV or per order)", "Ad performance commissions" (% of ad spend), and "Flat rate payments (per submission, retainers and bonuses)." [Vendor] — [jointrybe.com](https://jointrybe.com/)
- Terms: flat fees charged to the brand's card at Acceptance ("No deposits or pre-funding are required"); commissions charged "on a periodic basis (no less frequently than monthly)"; creator payouts on "the payout schedule displayed in the Services." Commission rate is locked per creator per program (cannot be reduced retroactively); clawbacks only for fraud, refunds/cancellations, or chargebacks if specified. Minimum payout threshold may apply. [Vendor] — [Brand Terms](https://jointrybe.com/brand/terms-of-service); [Creator Terms](https://jointrybe.com/creator/terms-of-service)
- Brand API exposes program rules like "10% of GMV plus a flat amount per order." [Independent, API docs] — [AnythingMCP](https://anythingmcp.com/guides/trybe-to-mcp)
- Wispr Flow (customer) pays 7% of ad spend, paid "every seven days", with a "smart retainer" ($1,000 floor for 25 videos, topped up only if commissions fall short). [Customer, self-reported] — [Statur](https://statur.co/creator-programs/); [WitsCode](https://witscode.com/blogs/wispr-flow-marketing-strategy-paid-ads)
- An App Store reviewer: "I really appreciate the weekly payment structure of most of the brands on the app." [Independent] — [App Store](https://apps.apple.com/us/app/trybe-creators/id6759299465)
- Reddit snippets: "Most do commission only or % of ad spend. Some do pay per submission." "The pay is 5% ad spend. They pay 10% GMV." "I have even seen some that pay a flat fee plus a percentage." [Independent, snippets only] — [r/UGCcreators](https://www.reddit.com/r/UGCcreators/comments/1vetdbf/if_you_use_trybe/); [19-day update](https://www.reddit.com/r/UGCcreators/comments/1wmo643/update_after_19_days_my_true_experience_trying/); [first commissions](https://www.reddit.com/r/UGCcreators/comments/1x9w6xn/made_my_first_commissions_from_trybe/)

Attribution method:
- FAQ: "Trybe has server-side last-click attribution built in — from click to checkout, tied back to the exact creator, submission, and sale in your store... For brands that prefer Meta's holistic performance reporting, we also support paying creators on Meta attribution — so you can choose the model." [Vendor] — [jointrybe.com](https://jointrybe.com/)
- Terms: "Every piece of Creator Content submitted through the Services is automatically assigned a unique identifying code that is paired with the content file"; when exporting to ad channels Trybe "may automatically apply Tracking Parameters (including UTMs and identifying codes)." Attribution may use "(i) advertising platform analytics from Connected Ad Accounts (e.g., Meta ad data), and (ii) data provided via Brand's connected ecommerce or analytics integrations (e.g., Shopify)." [Vendor] — [Brand Terms](https://jointrybe.com/brand/terms-of-service)
- API docs: "A submission's trybe_id (its last 8 characters) must appear on the destination URL and ad name of every ad built from it: that is how Trybe attributes ads and pays creators." [Independent, API docs] — [AnythingMCP](https://anythingmcp.com/guides/trybe-to-mcp)
- Pakter on why he built it: "Meta's attribution sucks. Meta tells you you made money when you didn't. It overattributes like crazy." [Vendor founder] — [Elevator Talks](https://www.youtube.com/watch?v=6ei4p6f8DtM)
- Anti-circumvention: Trybe uses "AI-based audio/visual and voice-signature comparison and similarity detection" to detect Trybe content run outside Connected Ad Accounts and may bill fees for such use; all ad accounts used must stay connected for 12 months after a campaign. [Vendor] — [Brand Terms](https://jointrybe.com/brand/terms-of-service)

Reporting, AI tagging, API/export:
- Reporting: creator and product leaderboards, "unlimited syncing of ad performance data", ROAS. [Vendor] — [jointrybe.com](https://jointrybe.com/)
- AI tagging: submissions auto-tagged by "angle, persona, and creative DNA" (examples shown: "Problem/Solution", "Gen-Z", "Unboxing"); API returns per-submission "angles" and a "transcript." [Vendor; API docs] — [jointrybe.com](https://jointrybe.com/); [AnythingMCP](https://anythingmcp.com/guides/trybe-to-mcp)
- Brand API: Bearer-token API (keys prefixed tk_live_), "API access is a feature of the brand account. If every call answers 403 feature_not_enabled, ask your Trybe contact to enable the Brand API." Endpoints: list creators (with sample obligations), creator performance (earnings, GMV, ad spend, purchases, ROAS by platform), list/get submissions (status, transcript, angles, download link), approve/reject/request revision. 300 requests per window; download links expire after about 20 minutes. [Independent, API docs] — [AnythingMCP, Oct 24 2026](https://anythingmcp.com/guides/trybe-to-mcp)
- "Trybe MCP is live now" (LinkedIn post approx. Oct 21 2026). [Vendor] — [Trybe LinkedIn](https://www.linkedin.com/company/trybeugc)
- Slashdot/SourceForge listing (vendor-supplied, screenshot dated Jul 14 2026) says "Has API: No" and lists only one integration (Meta Ads); this is outdated relative to the October API docs. [Directory listing] — [Slashdot GRIN vs Trybe](https://slashdot.org/software/comparison/GRIN-vs-Trybe/)
- Desktop: brand dashboard is web-based (login at jointrybe.com/auth/login); creator app is iOS and Android. A creator asked "if a desktop version is coming anytime soon" for creators. [Vendor; Independent] — [App Store](https://apps.apple.com/us/app/trybe-creators/id6759299465); [jointrybe.com](https://jointrybe.com/)

### Inferences
- The product is engineered around volume testing of many creator videos as Partnership Ads from the brand's own ad account, with Trybe's value being the approvals queue, auto-payouts and attribution. A brand that wants 5 to 20 carefully vetted creators and clinical-claims review can still use it, but most of the UX (leaderboards, 100 ads in 10 clicks, AI angle tagging) is built for hundreds of submissions.
- Claims review is not a product feature. Terms put all substantiation and FTC compliance on the brand, and Trybe explicitly "does not review, verify, or validate claim substantiation." A healthcare brand would need to do claims review in the approve/revise step manually (or via the API's pending-submission transcript field).
- The Brand API plus transcripts per submission is the most interesting hook for a small team wanting to pre-screen submissions for prohibited claims programmatically, but API access is gated and must be requested.

### Gaps
- No public help center or docs site was found (jointrybe.com/pricing returns 404; support page just gives an email). Exact revision-round defaults, review-period defaults, payout day-of-week, minimum payout threshold, and whether UTM parameters are literally "trybe=" could not be verified from public pages.
- Whether server-side attribution supports non-Shopify conversion events (lead forms, booking confirmations, Stripe payments) is not documented. See Key question 3.
- Whether there is a native Meta CAPI, GA4, HubSpot or Stripe integration: nothing found. Only Shopify, Meta, TikTok, AppLovin and Stripe (as payout rail) are named.

## Key question 2: Current pricing

### Takeaway
Vendor pricing (homepage FAQ, verified Oct 2026) is "free to start, and never more than 1.5%": 1.5% of attributed sales for sales commissions, 1.25% of ad spend for ad-spend commissions, 1.5% of creator earnings for flat fees/retainers/bonuses, "never stacked", "no seats, no contracts, no minimums." Processing fees and taxes can be added per the terms. Earlier in 2026 the flat-fee and retainer rates appear to have been higher (10% and 3%), so the schedule has changed at least once.

### Cited Findings
- Homepage FAQ: "Free to start, and never more than 1.5%. What changes is what it's charged on. Sales based commissions (% of GMV or per order): 1.5% of attributed sales. Ad performance commissions: 1.25% of ad spend. Flat rate payments (per submission, retainers and bonuses): 1.5% of creator earnings. Never stacked. No seats, no contracts, no minimums." [Vendor] — [jointrybe.com](https://jointrybe.com/)
- Independently re-checked and confirmed on Oct 14 and Oct 23 2026 by two competitors. [Competitor] — [Ad Army](https://adarmy.app/blog/ad-army-vs-trybe); [Socialync](https://www.socialync.io/ugc-alternatives/trybe)
- Head of Paid Media walkthrough (Sep 22 2026): "What Trybe costs: 1.5% of attributed sales, 1.25% of ad spend, never stacked." [Vendor staff] — [VideoHighlight description](https://videohighlight.com/v/J_aA4MV-aj4)
- Earlier schedule: an affiliate review captured when the App Store showed "approximately 1,400 ratings" (so roughly mid 2026) quotes the FAQ as "Commission-based creators: 1.5% of Trybe-attributed sales; Flat fee per order or submission: 10% of creator earnings; Retainers and one-time bonuses: 3% of creator earnings." [Independent, quoting vendor at the time] — [SEO Affiliate Domination review](https://www.seoaffiliatedomination.com/blog/trybe)
- Terms: Fees "may include (a) Creator compensation... (b) platform service fees as disclosed in the Services; and (c) applicable payment processing fees and Taxes." Platform fees "may be charged at Campaign creation, Acceptance, invoice issuance, or commission billing events." Disputes must be raised within 30 days. [Vendor] — [Brand Terms](https://jointrybe.com/brand/terms-of-service)
- There is no pricing page; "Trybe has no pricing page and lists no plans." No enterprise tier is published. "Book a Demo" link exists in the footer. [Competitor; Vendor] — [Socialync](https://www.socialync.io/ugc-alternatives/trybe); [jointrybe.com](https://jointrybe.com/)
- Brand API access is gated per account ("ask your Trybe contact to enable the Brand API"), which implies an account-management layer beyond self-serve. [Independent, API docs] — [AnythingMCP](https://anythingmcp.com/guides/trybe-to-mcp)
- Worked examples from a competitor: on $8,000 attributed sales the Trybe fee is $120; on $2,000 ad spend it is $25; on $1,000 flat creator pay it is $15. [Competitor] — [Socialync](https://www.socialync.io/ugc-alternatives/trybe)
- Cost critique: "commission pricing is cheap at low volume and expensive at high volume... at a few hundred thousand dollars of attributed sales a month, 1.5% is well past a $149 monthly subscription." [Competitor] — [Hubfluence](https://www.hubfluence.io/blog/trybe-review-alternative)
- Stripe processing: creators report "$0 withdrawal fees"; Trybe converts currency when a brand pays in another one. [Competitor summary] — [Socialync](https://www.socialync.io/ugc-alternatives/trybe)

### Inferences
- For BetterBrain the platform fee itself is trivial. If creators are paid as a % of ad spend (the SaaS/app model Wispr Flow uses), Trybe's cut is 1.25% of that spend: on $50k/month Meta spend that is $625/month. The real cost is the creator commission the brand chooses (Wispr pays 7% of spend; Pakter recommends ~10% GMV for ecommerce and says his own commissions run about a quarter of ad spend).
- The fee schedule changed between mid 2026 and October 2026 (flat-fee rate dropped from 10% to 1.5%), so expect further changes; the terms allow modification "upon posting."

### Gaps
- No evidence of enterprise tiers, minimums, or negotiated rates. Processing-fee percentages are not published.
- Could not confirm whether the 10%/3% schedule was official or a misread; only one source captured it.

## Key question 3: Non-Shopify, service, lead-gen and healthcare fit; integrations

### Takeaway
Trybe is built around Shopify plus Meta, but it explicitly serves "consumer apps and SaaS" by paying creators on % of ad spend or on Meta-reported attribution instead of Shopify orders. Non-ecommerce customers include Wispr Flow (AI dictation SaaS, 500 to 700 ads/month, 7% of spend), Cal AI (consumer app) and Rythm Health (a lab-testing / health company whose Head of Growth is a Trybe co-founder, paying 10% of ad spend). No telehealth, insurance-billed or lead-gen service customer was found, and no integrations beyond Shopify, Meta, TikTok, AppLovin and Stripe payouts were found. Clinical-claims review is contractually the brand's job.

### Cited Findings
- FAQ "Who uses Trybe?": "DTC brands, consumer apps, and SaaS — any consumer brand scaling through UGC and paid social." [Vendor] — [jointrybe.com](https://jointrybe.com/)
- Homepage logo wall: Cal AI, Final Boss Sour, Cuts Clothing, Pammys, Haus, JiYu Skin, Primal Queen, Rythm Health, Wispr Flow, Promix, BYLT Basics, Sand Cloud. [Vendor] — [jointrybe.com](https://jointrybe.com/)
- Directory description (vendor-supplied): "designed for DTC brands, consumer apps, SaaS companies, agencies, and media buyers." [Vendor via directory] — [Slashdot](https://slashdot.org/software/comparison/GRIN-vs-Trybe/)
- Pakter: "it's mainly ecom brands on tribe without a doubt and then like some sass some ads as well... The goal with tribe and we have new integrations coming soon is like not just Meta but Tik Tok, Snapchat, Apple, Google, YouTube, maybe X one day." He also cites a peptide company that "raised a million dollars at a 10 million valuation" then grew to "8 million ARR... And all they do is Tribe." [Vendor founder, Jul 2026] — [Elevator Talks](https://www.youtube.com/watch?v=6ei4p6f8DtM)
- Pay-on-Meta-attribution option: "For brands that prefer Meta's holistic performance reporting, we also support paying creators on Meta attribution." [Vendor] — [jointrybe.com](https://jointrybe.com/)
- Terms allow attribution from "advertising platform analytics from Connected Ad Accounts (e.g., Meta ad data)" independent of ecommerce integrations. [Vendor] — [Brand Terms](https://jointrybe.com/brand/terms-of-service)
- Brand API performance fields are "earnings, Trybe conversions and GMV, new and active submissions, ads running their content, ad spend, purchases, purchase value and ROAS"; no lead or custom-conversion field is described. [Independent, API docs] — [AnythingMCP](https://anythingmcp.com/guides/trybe-to-mcp)

Non-Shopify customers:
- Wispr Flow (SaaS/app): "Hector says ecommerce brands usually pay a percentage of GMV, but SaaS has a longer conversion cycle, so Wispr pays 7% of ad spend... payouts go out every seven days"; about 50 creators; "Trybe sent about 7,000 applications and Wispr accepted roughly five to seven"; runs on Meta, TikTok and AppLovin. [Customer, self-reported via Hector Serrano] — [WitsCode, Oct 18 2026](https://witscode.com/blogs/wispr-flow-marketing-strategy-paid-ads); [Statur, Oct 21 2026](https://statur.co/creator-programs/)
- Rythm Health: appears on Trybe's homepage; LinkedIn snippet categorises Rythm as "Medical and Diagnostic Laboratories"; Pakter Instagram reel (Apr 15 2026) lists "Rythm Health 10% of ad spend" among brand offers; Trybe co-founder/COO Jeremy Kaminsky is also "Head of Growth, Rythm Health, Sep 2025 - Present." Pakter named "Rhythm" among his September 2026 top brand picks for creators. [Vendor; snippets] — [Trybe LinkedIn snippet](https://www.linkedin.com/company/trybeugc); [Pakter reel snippet](https://www.instagram.com/reel/DXKnOplCSY6/); [Kaminsky LinkedIn snippet](https://www.linkedin.com/in/jeremykaminsky); [Statur citing Pakter TikTok](https://statur.co/creator-programs/)
- Cal AI (consumer app) is a logo customer and the homepage's example "Creator program." [Vendor] — [jointrybe.com](https://jointrybe.com/)
- A LinkedIn performance marketer: "A creator makes a video. We run it as an ad on Meta, AppLovin or TikTok." [Independent practitioner snippet] — [LinkedIn post](https://www.linkedin.com/posts/obiomamunachi_performancemarketing-tiktokads-marketinganalytics-activity-7514281387626188800-XJ_Q)
- A Reddit weekly collab thread mentions a "healthcare brand" where "Scripts are reviewed before filming" but it is not clear this is on Trybe. [Independent snippet] — [r/UGCcreators weekly thread](https://www.reddit.com/r/UGCcreators/comments/1woe759/weekly_ugc_collab_opportunities_thread_9232026/)
- Statur's analyst note: "Cal AI and Blake Anderson's apps proved the model on low-price consumer subscriptions. We found no documented B2B or high-ticket SaaS case." [Independent] — [Statur](https://statur.co/creator-programs/)

Healthcare / regulated claims posture:
- Brand Terms 3.1.3: brand is "solely responsible... for substantiating all express and implied claims (including health, performance, comparative, or efficacy claims). Trybe does not review, verify, or validate claim substantiation." Brand indemnifies Trybe for advertising-law claims. Trybe may remove content it deems a "legal, regulatory, reputational, or platform-policy risk... even if previously approved or published." [Vendor] — [Brand Terms](https://jointrybe.com/brand/terms-of-service)
- Creator Terms 4.2: creator content must "truthfully and accurately reflect Creator's genuine opinion, experience, and use of the Brand's products or services" and comply with 16 CFR Part 255; creators indemnify for "false, misleading, or unsubstantiated claims." [Vendor] — [Creator Terms](https://jointrybe.com/creator/terms-of-service)
- Data: "Trybe does not require or intentionally collect personal customer information such as customer names, email addresses, phone numbers." Users may not "input sensitive personal information or other regulated data." No HIPAA, BAA, SOC 2 or DPA language found on public pages (terms reference "any Data Processing Addendum" without linking one). App Store privacy label: "Data Not Collected"; Google Play: may collect "Personal info and Device or other IDs." [Vendor] — [Brand Terms](https://jointrybe.com/brand/terms-of-service); [App Store](https://apps.apple.com/us/app/trybe-creators/id6759299465); [Google Play](https://play.google.com/store/apps/details?id=com.trybe.creator.app&hl=en_US)
- An independent reviewer lists "Highly Regulated Businesses: Health, finance, legal, and other regulated products require careful claim control and compliance review" under "Who may not like Trybe." [Independent] — [SEO Affiliate Domination](https://www.seoaffiliatedomination.com/blog/trybe)

Integrations beyond Shopify:
- Named anywhere: Shopify (products, orders, inventory), Meta Ads Manager, TikTok Ads Manager, AppLovin, Stripe (payouts, 170+ countries), Brand API / MCP. [Vendor; API docs] — [jointrybe.com](https://jointrybe.com/); [Brand Terms](https://jointrybe.com/brand/terms-of-service); [AnythingMCP](https://anythingmcp.com/guides/trybe-to-mcp)
- Directory integration matrix (Jul 2026 snapshot) marks Shopify, Shopify Plus, WooCommerce, Magento, TikTok, Instagram, YouTube as "No" and only Meta Ads "Yes"; treat as a stale, incomplete vendor listing. [Directory] — [Slashdot](https://slashdot.org/software/comparison/GRIN-vs-Trybe/)

### Inferences
- A BetterBrain program would almost certainly run on the "% of ad spend" or "Meta attribution" rail rather than server-side order attribution, because there is no Shopify order to tie a sale to. That is exactly how Wispr Flow and Rythm Health (per Pakter) are configured, so it is a supported pattern, not a workaround.
- Paying on ad spend decouples creator pay from BetterBrain's eligibility-check conversions; the brand itself must still measure CPL/CAC per creator in Meta or its own CRM. Trybe's leaderboard would rank creators by spend and Meta-reported purchases, which for a lead-gen funnel means Meta custom conversions must be mapped as "purchases" or ignored.
- Nothing in the public terms blocks a health-coaching service, but Trybe gives zero compliance tooling. Claims review would be BetterBrain's manual approve/revise step; the per-submission transcript in the API is the only lever for semi-automation.
- The Rythm Health relationship is not an arm's-length customer reference: its Head of Growth co-founded Trybe.

### Gaps
- No telehealth, insurance-billed, or appointment-booking customer found. No evidence either way on whether Trybe can ingest lead or booking conversions (via Meta custom conversions or a webhook) as "attributed results."
- HubSpot, Stripe Checkout (as a sales source), GA4, Meta CAPI integrations: none found; absence in public material is not proof they do not exist (the help center is not public).
- Whether Trybe has a BAA, SOC 2 report or DPA: not found.

## Key question 4: Company facts

### Takeaway
Trybe Tech, Inc. was founded in 2025 by Lukas Pakter (founder of activewear brand Haus, Arizona 2019 to 2023 grad) with co-founder/COO Jeremy Kaminsky; Dylan Harari (ex SuperOrdinary) joined as co-founder/CRO in June 2026. Legal address 600 Guadalupe St, Austin TX; LinkedIn shows 11 to 50 employees ("30 employees") and claims "25,000+ brands and 300,000+ creators." No venture funding announcement was found; the site says it is "built and backed by some of the most respected founders and media buyers in consumer brands." It positions itself as "TikTok Shop for UGC ads" and against flat-fee UGC, agencies, and influencer marketing rather than against named software rivals.

### Cited Findings
- Legal entity and address: "Trybe Tech, Inc. — Attn: Legal Department, 600 Guadalupe St., Unit 4416, Austin, Texas 78701"; Texas law, Travis County venue, AAA arbitration with 30-day opt-out. Footer: "© 2026 Trybe Tech Inc." [Vendor] — [Brand Terms](https://jointrybe.com/brand/terms-of-service); [Support page](https://jointrybe.com/support)
- Google Play developer: "Trybe Tech Inc., kyle@jointrybe.com, 600 Guadalupe St, Austin, TX 78701-3184." [Vendor] — [Google Play](https://play.google.com/store/apps/details?id=com.trybe.creator.app&hl=en_US)
- Founded 2025 (directory listing and LinkedIn). [Vendor via directories] — [Slashdot](https://slashdot.org/software/comparison/GRIN-vs-Trybe/); [Trybe LinkedIn](https://www.linkedin.com/company/trybeugc)
- LinkedIn: "The command center for creator marketing. Trusted by 25,000+ brands and 300,000+ creators." Industry: Marketing Services. Company size 11-50; "View all 30 employees." 2,580 followers. [Vendor] — [Trybe LinkedIn](https://www.linkedin.com/company/trybeugc)
- Lukas Pakter: "Founder of Trybe, Haus, and Outliers"; location New York City Metropolitan Area; University of Arizona 2019-2023; co-founder per podcast. [Vendor founder] — [Pakter LinkedIn](https://www.linkedin.com/in/lukas-pakter-402117204); [Elevator Talks](https://www.youtube.com/watch?v=6ei4p6f8DtM)
- Pakter's Haus trajectory per his own posts: "$1M to $9M last year," projecting "$80M this year"; another post says $1M → $9M → $60M+; Haus runs "6000+ unique high quality ads per month" with top creators earning "$50k+ per month in commissions." [Vendor founder, self-reported] — [Pakter LinkedIn post](https://www.linkedin.com/posts/lukas-pakter-402117204_my-brand-has-gone-from-1m-9m-last-year-activity-7493306866098294784-_6t7)
- Jeremy Kaminsky: "Co-Founder, COO/CGO, Trybe, Jun 2025 - Present"; also "Head of Growth, Rythm Health, Sep 2025 - Present"; "Currently managing $150M/year of paid media spend." [Snippet] — [Kaminsky LinkedIn](https://www.linkedin.com/in/jeremykaminsky)
- Dylan Harari: "Chief Revenue Officer | Co-founder, Trybe, Jun 2026 - Present"; previously 4 years at SuperOrdinary (Global Head of Creators). [Snippet] — [Harari LinkedIn](https://www.linkedin.com/in/dylanharari)
- David Parrottino: "Head of Paid Media at Trybe" (self-described, Sep 2026). [Vendor staff] — [VideoHighlight](https://videohighlight.com/v/J_aA4MV-aj4)
- Backing: "Trybe is built and backed by some of the most respected founders and media buyers in consumer brands." No investors named. [Vendor] — [jointrybe.com](https://jointrybe.com/)
- Origin story: Pakter built the first version to replace manual weekly creator payouts for his own brand (team of five managing ~20 creators and ~400 ads/month; "in March [2026], we did 3500 ads and it was just me"). He credits "the Hudson method" (Comfort founder) for the TikTok-to-Meta creator playbook. [Vendor founder] — [Elevator Talks](https://www.youtube.com/watch?v=6ei4p6f8DtM)

Scale claims (all vendor):
- "We just passed $25M paid out to creators on Trybe," up from $10M eight weeks earlier; creator content drove "$160M+ in tracked sales" and "$325M+ in purchases reported by Meta"; "$50M is coming soon" (LinkedIn, approx. Oct 14 2026). — [Trybe LinkedIn](https://www.linkedin.com/company/trybeugc)
- Harari: "1M ads have been submitted to brands on Trybe"; creators paid "$20M+ over the past 6 months" (approx. early Oct 2026). — [Harari LinkedIn post](https://www.linkedin.com/posts/dylanharari_were-evolving-trybe-creators-have-been-activity-7512946916004057088-ecHY)
- Podcast description (Jul 31 2026): "uploading over 5,500 ads a month" (Haus alone); Pakter: ~1,000 brands now, "in a couple years it'll probably be 5,000." — [Elevator Talks](https://www.youtube.com/watch?v=6ei4p6f8DtM)
- Pakter's "top brands on Trybe" examples: BYLT Basics, Cuts, Sand Cloud, Final Boss Sour (early adopters); Hoperings, Kiaura, Taste Flavors Co (fast growers). — [Elevator Talks](https://www.youtube.com/watch?v=6ei4p6f8DtM); [Pakter LinkedIn post](https://www.linkedin.com/posts/lukas-pakter-402117204_my-brand-has-gone-from-1m-9m-last-year-activity-7493306866098294784-_6t7)
- Homepage case studies: Final Boss Sour "$300K → $2.1M/mo Meta attributed revenue, CPA $35→$20 in 6 months"; KIAURA "$350K → $2.1M/mo, CPA $95→$80 in 8 months"; Sand Cloud "+40% total revenue in 3 months"; JiYu "$50K → $2.5M/mo DTC revenue in 6 months." — [jointrybe.com](https://jointrybe.com/)

Positioning and competitors per Trybe:
- Tagline: "It's like TikTok Shop for UGC ads." Pakter: "Tribe is Tik Tok shop for UGC... we want to build Salesforce for DTC or Uber for ads." [Vendor] — [jointrybe.com](https://jointrybe.com/); [Elevator Talks](https://www.youtube.com/watch?v=6ei4p6f8DtM)
- Against attribution tools: "Standalone tools charge $500+/mo for this." [Vendor] — [jointrybe.com](https://jointrybe.com/)
- Against flat-fee UGC/agencies: podcast description says creators on Trybe "outsell traditional UGC, influencers, and agencies combined"; Pakter mocks hiring a "$180k a year" creative strategist. [Vendor] — [Elevator Talks](https://www.youtube.com/watch?v=6ei4p6f8DtM)
- Readiness threshold per Pakter: brand should be doing "at least six figures a month" in Meta revenue "cuz you have to think backwards... the creators can actually make money"; he recommends ~10% commission and spends "a quarter of my ad spend on creator commissions." [Vendor founder] — [Elevator Talks](https://www.youtube.com/watch?v=6ei4p6f8DtM)
- Directories place it against GRIN, Superfiliate, Social Snowball, SideShift, Insense, Billo, JoinBrands, Influee, Hubfluence, Ad Army. [Directories / competitors] — [Slashdot](https://slashdot.org/software/comparison/GRIN-vs-Trybe/); [Socialync](https://www.socialync.io/ugc-alternatives/trybe); [Ad Army](https://adarmy.app/blog/ad-army-vs-trybe)

### Inferences
- The "25,000+ brands" LinkedIn claim conflicts with Pakter's July statement of roughly 1,000 brands; the larger number likely counts sign-ups rather than active programs. Treat both as unverified.
- No funding announcement, Crunchbase profile or press release for Trybe Tech was found. Combined with the "backed by founders and media buyers" language, the company appears angel/operator-funded or bootstrapped off Haus. This is a vendor-stability consideration for a buyer.
- Headcount of roughly 30 with support hours Mon to Fri 9 to 5 EST and a 24-hour response target (terms 2.7) is consistent with a self-serve product; small brands should not expect managed service.

### Gaps
- Funding amount, investors, valuation: not found. Headcount beyond LinkedIn's "30 employees": not found.
- "Outliers" (Pakter's third venture) could not be identified.
- X profiles (@TrybeUGC, @LukasPakter) could not be fetched (x.com and xcancel both blocked); only search snippets were available.

## Key question 5: Independent reviews and criticism

### Takeaway
There are no G2, Capterra or Trustpilot listings for Trybe UGC. Independent signal comes from the creator side: 4.9 stars on both app stores (5.4K iOS ratings, 524 Android reviews) but detailed Reddit and App Store write-ups describe commission-only offers, brands that approve slowly or ghost, approved videos never run, a punitive "sample score," bugs, and a bias toward quantity over quality. Brand-side criticism is limited to competitor pieces: commission fees scale with success, 12-month connected-account and non-circumvention clauses, no TikTok Shop coverage, and no managed service.

### Cited Findings

Review-site coverage:
- Search for Trybe UGC on G2, Capterra and Trustpilot returned nothing; the only Trustpilot "Trybe" page is for thetrybe.agency (unrelated, 3 reviews). [Independent] — [Trustpilot thetrybe.agency](https://www.trustpilot.com/review/thetrybe.agency)
- Slashdot/SourceForge: 0 ratings for Trybe. [Directory] — [Slashdot](https://slashdot.org/software/comparison/GRIN-vs-Trybe/)

App store ratings (creator-side only):
- Apple App Store: 4.9 stars, 5.4K ratings, #55 in Business (top free), 18+, iOS 18 required, version 1.3.7 released 7 hours before capture; launched March 24 2026 per Socialync; updates roughly weekly (29 versions listed Jun to Oct 2026). [Vendor listing] — [App Store](https://apps.apple.com/us/app/trybe-creators/id6759299465); [Socialync](https://www.socialync.io/ugc-alternatives/trybe)
- Google Play: 4.9 stars, 524 reviews, 10K+ downloads, updated Oct 27 2026. [Vendor listing] — [Google Play](https://play.google.com/store/apps/details?id=com.trybe.creator.app&hl=en_US)
- Rating growth: ~1,400 iOS ratings at the time of one mid-2026 review versus 5,182 on Oct 23 and 5.4K on Oct 28 2026. [Independent] — [SEO Affiliate Domination](https://www.seoaffiliatedomination.com/blog/trybe); [Socialync](https://www.socialync.io/ugc-alternatives/trybe)

Creator complaints (App Store, verbatim-ish):
- "I've been making UGC for 4+ years... Seems like the brands really just want a bunch of videos/drafts and don't care as much for quality/original ideas... brands not choosing to run/ taking months to see any views or $$ on your already approved videos. Also a lot of brands never reply on the messages/ or just reply with a fake ai copy paste... [sample score] 2/8... other brands can see that and will deny you!" Trybe's Sep 2 2026 reply: "Brands sitting on approved videos and going quiet on messages are real problems and we're working on both, including holding brands to response and usage expectations... we're rethinking how that's calculated." [Independent + vendor] — [App Store](https://apps.apple.com/us/app/trybe-creators/id6759299465)
- "too many bugs": cannot view sent attachments in chats, cannot add more than 3 of 5 "featured work" videos. [Independent] — [App Store](https://apps.apple.com/us/app/trybe-creators/id6759299465)
- One 5-star review on the listing is an off-topic hearing-aid testimonial ("Lunex Air Hearing Aids"), suggesting some ratings are low quality. [Independent observation] — [App Store](https://apps.apple.com/us/app/trybe-creators/id6759299465)

Creator positives (App Store):
- "Newbie to UGC... I've made over $1.8k on Trybe already... the videos are whitelisted so I never have to post them on my page." "I've made more money on Trybe than any other platform." "I really appreciate the weekly payment structure of most of the brands." [Independent] — [App Store](https://apps.apple.com/us/app/trybe-creators/id6759299465)

Reddit (r/UGCcreators; only search snippets were retrievable, full threads blocked):
- "IF YOU USE TRYBE" (Jul/Aug 2026, 99 upvotes per a cross-reference): OP worked with 20+ brands, built a portfolio, then saw a drop in July; advice: "Approve the Partnership Ads request ASAP. Partnership Ads enabled + volume + creative variation + brands with real scale." Also: "Most do commission only or % of ad spend. Some do pay per submission." and "it can be a great platform for beginners... and creators who are large quantity creators." — [thread](https://www.reddit.com/r/UGCcreators/comments/1vetdbf/if_you_use_trybe/)
- "My True Experience Trying Trybe for a Month" + 19-day update: "Over 700 link clicks and no sales yet. they messaged me saying they changed the compensation to 10% commission per sale." "They haven't responded to my 3rd video. It took over a week for them to approve anything. The pay is 5% ad spend. They pay 10% GMV." "Jewelry Brand 5 ($0): Sent me 2 samples and I submitted 2 videos..." — [thread](https://www.reddit.com/r/UGCcreators/comments/1w5iox1/my_true_experience_trying_trybe_for_a_month/); [update](https://www.reddit.com/r/UGCcreators/comments/1wmo643/update_after_19_days_my_true_experience_trying/)
- "My honest review of Trybe so far": "I've been on Trybe for 14 days, and I'm struggling to see the long-term appeal. I'm used to making $400–$500 per UGC video, so creating tons..." — [thread](https://www.reddit.com/r/UGCcreators/comments/1xa072m/my_honest_review_of_trybe_so_far/)
- "How do you know which brands are worth creating for": "I've been accepted by several brands and created 7 videos so far. Only 3 have been run as ads. Some of the brands ghost after submitting..." — [thread](https://www.reddit.com/r/UGCcreators/comments/1wcwzic/how_do_you_know_which_brands_are_worth_creating/)
- "Trybe Has Changed My Mind": "The brands need to put ad spend behind your video, and if they do, and you can make converting videos, you will do well on this app." — [thread](https://www.reddit.com/r/UGCcreators/comments/1x20hps/trybe_has_changed_my_mind/)
- A Facebook summary of Reddit discussion: "Most people say you have to apply to 50-100 brands to start hearing back, and earnings vary a lot — some make $1 in 3 weeks while others land $1k retainers." [Aggregator snippet] — [facebook.com/fb-answers](https://www.facebook.com/fb-answers/trybe-ugc-reddit-discussion/)
- A thread titled "Trybe Tips for brands from owner Lucas Pakter" lists "Pick the right creators instead of inviting and sampling everyone; Give them resources and..." [snippet] — [thread](https://www.reddit.com/r/UGCcreators/comments/1woe1sb/trybe_tips_for_brands_from_owner_lucas_pakter/)

Brand-side criticism (competitor and analyst pieces):
- Fees scale with success; "Commission never stops compounding, and the software does not get better because you sell more." [Competitor] — [Hubfluence, Sep 30 2026](https://www.hubfluence.io/blog/trybe-review-alternative)
- "Its terms require every ad account you run Trybe content through to stay connected for 12 months after a campaign. Trybe may use AI similarity detection to find off-platform use, and a 12-month non-circumvention clause covers creators you met there." [Competitor] — [Socialync](https://www.socialync.io/ugc-alternatives/trybe)
- "Software you run yourself (a demo can be booked)" versus managed services; revision limits and turnaround "not published." [Competitor] — [Ad Army](https://adarmy.app/blog/ad-army-vs-trybe)
- Brand cons list from an independent reviewer includes: "Connected-account requirements; Anti-circumvention restrictions; Twelve-month relationship restrictions; AI similarity detection may create disputes; Brand remains responsible for legal claims; Trybe does not validate advertising substantiation; Platform can suspend access or remove content; Performance claims on the homepage are vendor case studies." [Independent] — [SEO Affiliate Domination](https://www.seoaffiliatedomination.com/blog/trybe)
- Analyst critique of the model: "Commissions follow spend... The incentive points at the auction"; "Fifty copies may count as one ad"; "Ad permissions can disappear. A creator can revoke a partnership ad at any time." [Independent analyst] — [Statur, Oct 21 2026](https://statur.co/creator-programs/)
- Pakter himself says 90% of the first 100 brands he pitched "didn't even finish setting up their account," and that a brand running ~1,000 ads/month was failing because creators earned too little (5% commission, 1.5 ROAS). [Vendor founder] — [Elevator Talks](https://www.youtube.com/watch?v=6ei4p6f8DtM)

Payout-delay or non-payment complaints:
- None found specific to Trybe itself. Complaints are about brands not running approved videos (so commission-only creators earn nothing) rather than Trybe failing to remit. Creator Terms state Trybe "does not guarantee Brand solvency... or payment by Brands." [Vendor] — [Creator Terms](https://jointrybe.com/creator/terms-of-service)

Exclusivity:
- No creator exclusivity is imposed by Trybe; the non-circumvention clause (12 months) binds both sides to keep introduced relationships on-platform. Brand licenses are non-exclusive. [Vendor] — [Brand Terms](https://jointrybe.com/brand/terms-of-service); [Creator Terms](https://jointrybe.com/creator/terms-of-service)

### Inferences
- The creator-side pattern (commission-only, brands slow to approve or never run content) is the direct mirror of the brand-side promise (near-zero cost for losers). For a brand that will approve selectively and run few ads, expect creators to be wary unless a flat fee or smart retainer is offered; several creators say they only engage with brands paying a base.
- Because the complaints are about brand behaviour, a brand that reviews quickly and pays a floor would stand out on the marketplace; Trybe says it is adding "response and usage expectations" for brands, which could become an obligation.
- There is essentially no independent brand-side review corpus yet (no G2/Capterra, 0 Slashdot ratings). Any buyer comparison must rely on vendor claims, competitor pieces and a demo.

### Gaps
- Full Reddit thread text (comments, dates, votes) could not be retrieved; Reddit blocked all fetch paths. Quotes above are from search-engine snippets and should be re-checked in a browser before citing externally.
- Facebook group discussions (startugc group) could not be fetched.
- No YouTube review transcripts could be pulled (YouTube rate-limited yt-dlp; only the Elevator Talks podcast was retrieved via a third-party transcript). The David Parrottino brand walkthrough (21:58, Sep 22 2026, 1,802 views) and "Complete Trybe Tutorial (2026)" were not transcribed.

## Key question 6: News and changes, 2025 to 2026

### Takeaway
Trybe is roughly 18 months old and shipping fast: company founded mid 2025; creator app launched March 2026; brand terms rewritten August 2026; TikTok and AppLovin ad placements, a Brand API and an MCP server all announced in October 2026; the fee schedule for flat fees changed during 2026; cumulative creator payouts reportedly went from $10M to $25M in about eight weeks (Aug to Oct 2026). No acquisition or funding news found.

### Cited Findings
- Jun 2025: Kaminsky's co-founder start date; company founded 2025. — [Kaminsky LinkedIn snippet](https://www.linkedin.com/in/jeremykaminsky); [Slashdot](https://slashdot.org/software/comparison/GRIN-vs-Trybe/)
- Feb 20 2026: Creator Terms effective date. — [Creator Terms](https://jointrybe.com/creator/terms-of-service)
- Mar 24 2026: Trybe Creators iOS app launched. — [Socialync](https://www.socialync.io/ugc-alternatives/trybe)
- Mar 2026: Pakter's Haus running 3,500 Trybe ads/month solo. — [Elevator Talks](https://www.youtube.com/watch?v=6ei4p6f8DtM)
- Jun 2026: Dylan Harari joins as co-founder/CRO. — [Harari LinkedIn](https://www.linkedin.com/in/dylanharari)
- Jul 31 2026: Elevator Talks podcast; "5,500 ads a month" uploaded; roughly 1,000 brands. — [Elevator Talks](https://www.youtube.com/watch?v=6ei4p6f8DtM)
- Aug 8 2026: Brand Terms effective date (adds Connected Ad Accounts, similarity detection, charging-for-use provisions). — [Brand Terms](https://jointrybe.com/brand/terms-of-service)
- Sep 22 2026: Head of Paid Media publishes brand walkthrough citing current 1.5%/1.25% pricing. — [VideoHighlight](https://videohighlight.com/v/J_aA4MV-aj4)
- Early Oct 2026: TikTok and AppLovin placements announced; "1M ads submitted"; "$20M+ paid to creators over the past 6 months." — [Harari LinkedIn](https://www.linkedin.com/posts/dylanharari_were-evolving-trybe-creators-have-been-activity-7512946916004057088-ecHY)
- Oct 8 2026: Wispr Flow's Hector Serrano publishes a 2M-view X video describing its Trybe program. — [WitsCode](https://witscode.com/blogs/wispr-flow-marketing-strategy-paid-ads)
- Mid Oct 2026: "$25M paid out to creators" (from $10M eight weeks prior), "$160M+ tracked sales." — [Trybe LinkedIn](https://www.linkedin.com/company/trybeugc)
- Oct 21 to 24 2026: "Trybe MCP is live now"; third-party connector documents the Brand API. — [Trybe LinkedIn](https://www.linkedin.com/company/trybeugc); [AnythingMCP](https://anythingmcp.com/guides/trybe-to-mcp)
- Pakter X: monthly free AppLovin ad credits offered via Trybe (undated snippet, 2026). — [x.com/LukasPakter](https://x.com/LukasPakter)
- Pricing change during 2026: flat-fee platform fee quoted as 10% (and retainers 3%) in a mid-2026 capture versus 1.5% in Sep/Oct 2026. — [SEO Affiliate Domination](https://www.seoaffiliatedomination.com/blog/trybe); [jointrybe.com](https://jointrybe.com/)
- Unrelated: the Jan 2026 "$30M Series A" headlines are for try.be (UK spa software). — [FinSMEs](https://www.finsmes.com/2026/01/trybe-raises-30m-in-series-a-funding.html)

### Inferences
- Growth metrics are self-reported and jumped quickly ($10M to $25M payouts in eight weeks), consistent with a few large brands (Haus, Wispr Flow, Final Boss Sour, KIAURA) driving most volume.
- Rapid changes to terms, fees and channels mean any evaluation should be re-verified at contract time; the terms allow unilateral changes effective on posting.

### Gaps
- No funding, acquisition, or press coverage from mainstream trade press (no Modern Retail, Digiday, TechCrunch articles found). Coverage is founder social posts, podcasts, and competitor comparison pages.
- X posts from @TrybeUGC (statuses 2114753489956168143 and others in Oct 2026) exist but could not be read.
