<!-- Source: ~/Documents/AI-OS/projects/betterbrain/briefs/2026-09-19/research-synthesis-and-recording-guide.md -->

# BetterBrain: presentation and research guide

For Annabel | 19 September 2026 | Revised to lead with Trybe, Meta and future Jev use

## The central argument

"I want to help BetterBrain build a creator program that can produce useful content consistently, learn from advertising results and improve each round. Trybe could organize that work today. Over time, a model such as Jev could help the team review submissions and turn those learnings into more focused decisions."

The revised brief leads with software's practical value and published results. Your onboarding experience remains a concrete application, while Emily illustrates production activity. Her unverified financial results no longer carry the business case.

Names for the presentation: **Trybe**, **Jev** (TypeSafe AI's model), **Meta Ads Manager**, and **Andromeda** (Meta's ad retrieval system). Facebook and Instagram are Meta's advertising surfaces. "Meta" and "Ads Manager" are not two separate software purchases in this plan.

## How to present it

Record a four-to-five-minute walkthrough of the three-page PDF. Use page one for the case for software, page two for your proposed system and AI thinking, and page three for the BetterBrain test. A short screen recording is enough; you do not need a produced promotional video.

| Time | Show | Explain |
|---|---|---|
| 0:00-0:40 | Recommendation | Why a consistent creator program needs an organized workflow |
| 0:40-1:40 | Published results table | The opportunity, the source of each metric and what the examples establish |
| 1:40-2:10 | Meta research | Why varied, useful creative is worth testing |
| 2:10-3:25 | Workflow and Jev | How the tools could work together; what exists and what needs testing |
| 3:25-4:30 | BetterBrain pilot | Concepts, budget assumptions, measures and the next decision |

## Draft talk track

"Brian, the main opportunity I see is building a repeatable creator program, where we can produce useful content consistently and learn what helps people take the next step with BetterBrain.

"As we add creators, we also add briefs, submissions, revisions, permissions and payments. That is why I have been looking at creator-management software, particularly Trybe. I would want to see how much of that coordination it can take off the team's plate, while giving us a clearer connection between the content we commission and the ads we run.

"This table shows three examples Trybe publishes. I would walk you through the starting and ending figures and their time periods. They are substantial reported changes, and they make the platform worth investigating. They are selected vendor case studies, so I would not use them as a forecast for BetterBrain. The Care/of example underneath is useful for a different reason: it describes the time a small team says it saved using creator software.

"The connection to Meta is that its advertising systems are becoming better at selecting relevant ads from a much larger pool. My takeaway is that we should make it easier to test different questions, stories and demonstrations. These examples support investigating that approach, although they do not isolate which part of the growth came from the software or the algorithm.

"The longer-term idea is what interests me most. Trybe would organize the creator work. Our team would approve content. Meta would run the ads, and we would review the results alongside our own member outcomes. Those findings would feed the next round of briefs.

"Then I would explore whether Jev could make parts of that loop easier. For example, it could work from a transcript to check whether a submission answers the question in the brief and includes the next step. It could categorize videos by the question they answer. Once those categories are connected to the actual ad results, we could use them to focus the next round of content.

"That connection is something I would prototype, not something I am saying already exists. Jev currently works with text, so video needs preparation first. We would also need to check what Trybe lets us export or connect, and whether this adds value beyond its existing AI tagging. People would still approve content and decide what to spend.

"For BetterBrain, I would start small: a few creators showing what happens after signup, how existing results can fit into the process, and what they learn from their experience. My own experience also gave me ideas about keeping people engaged while waiting for their labs. I have included an illustrative budget so we can discuss the scale, but the rates and test spend need to be agreed.

"I would like to start by reviewing one existing creator collaboration with you and then seeing Trybe demonstrate that workflow. From there we can define a pilot with clear ownership, costs and measures of success."

## If you choose slides instead

Use five slides: (1) the opportunity and coordination problem; (2) the published results table; (3) the connection to Meta's research; (4) the Trybe-to-Meta workflow with Jev explicitly marked as a future experiment; (5) BetterBrain's pilot and decision. Keep each case's source and metric label visible. Do not place the Aspire figures under a Trybe heading without identifying Aspire.

## Explaining the proposed AI connection

The practical sequence is:

1. Export authorized briefs and submissions from Trybe, if supported.
2. Transcribe video using a separate tool.
3. Ask Jev bounded questions about the prepared text and approved brief. Return tags or review flags.
4. Have a person review the whole video and approve it in the creator workflow.
5. Run approved ads through Meta and record which asset maps to each ad ID.
6. Use reporting software to calculate results and connect asset tags to permitted ad data and approved aggregate member outcomes.
7. Use those results and Jev's structured suggestions to help the team choose the next briefs. A human or a writing model produces the prose.

This is a proposed design, not a verified native connection. Keep patient-level records in approved internal systems. Do not suggest that Jev has access to Meta's user-level targeting data or can determine why an individual was shown an ad.

An initial experiment can use a manually prepared sheet. There is no need to promise a release date or wait for speculative future features. The open questions are access, accuracy and value: can the current model help with this specific work, and does it outperform the existing process enough to justify the connection?

## Questions Brian might ask

**Does buying Trybe produce these revenue increases?** The published cases show reported outcomes among selected customers. They do not establish average results or isolate Trybe from creator quality, offer, spend and other changes. The pilot should test our economics and operating capacity.

**Does this prove Andromeda rewards more videos?** No. Andromeda's research concerns retrieval and personalization across a large ad pool. The practical hypothesis is to create meaningfully different, useful content and measure it. There is no established required ad count or guaranteed return.

**Is the August 2026 Meta article the same research?** It describes related sequence-modeling advances within GEM, including cached user representations and real-time ranking. Meta reports cumulative conversion improvements alongside broader model changes. Those results are not Trybe results and do not measure a creator-volume experiment. [Meta's August article](https://engineering.fb.com/2026/08/05/ml-applications/from-user-sequences-to-scaling-laws-a-multi-stage-architecture-for-metas-ads-ranking/).

**Why add Jev if Trybe already has AI?** Only to fill a demonstrated gap: for example, BetterBrain-specific brief checks or priorities informed by our aggregate member outcomes. First inspect Trybe's existing tagging and reporting. Avoid paying to rebuild what it already does well.

**Will Jev write briefs or watch videos?** Its documented role is structured judgments. Current input is text only. Transcription or other preprocessing supplies the evidence; writing comes from a person or a different model. A transcript does not show visual disclosures, execution or editing quality. [TypeSafe introduction](https://docs.typesafe.ai/introduction), [model specifications](https://docs.typesafe.ai/models).

**How do we know the AI helps?** Compare suggestions with human labels on 30-50 authorized examples. Keep a separate evaluation portion. Track review time, wrong tags, unnecessary flags and missed important issues. This establishes early feasibility, not autonomous reliability.

**What about Emily?** The [September 18 catalog](../../research/2026-09-18/emily-ad-catalog.md) records public advertising activity. Annabel clarified that her dad discussed Emily's success; she has not seen the earnings or growth figures. The original source, metric and period remain open leads. Do not claim a dollar contribution to Rythm's growth.

## Sources and scope

The revised [Brian brief](brian-brief.md) links the current primary sources beside the claims. Trybe's case summaries and fees, Aspire's Care/of case, Meta's research and TypeSafe documentation were checked for this revision. Calculated multiples and percentage changes are arithmetic from source endpoints, not additional reported metrics. The pilot budget is explicitly hypothetical.

Earlier project research: [creator workflow assessment](../../research/2026-09-19-creator-program-build-or-buy.md), [Jev feasibility notes](../../research/2026-09-19-jev-workflow-fit.md), [original growth research](../../research/2026-09-18/research-brief.md). The supplied personal notes remain the source for the assessment, text/email and Function-upload observations.

The [first Slack conversation](https://ventures-above.slack.com/archives/C0ARQ16207M/p1788178903205559) and [second Slack conversation](https://ventures-above.slack.com/archives/C0ARQ16207M/p1783126612232279) were not accessed. YouTube/newsletter ideas remain possible follow-on channels; the supplied video's transcript was not reviewed in this synthesis. No outreach, purchase, campaign or integration was executed.

Reusable presentation rule: distinguish vendor-reported business outcomes, platform engineering metrics and our proposed experiment. They can support the same decision without becoming proof of the same claim.
