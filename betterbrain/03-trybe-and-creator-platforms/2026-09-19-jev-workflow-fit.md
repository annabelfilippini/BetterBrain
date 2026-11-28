<!-- Source: ~/Documents/AI-OS/projects/betterbrain/research/2026-09-19-jev-workflow-fit.md -->

# Jev in BetterBrain's creator advertising workflow

Research assessment · September 19, 2026 · No integration or paid trial executed

## Decision

Prototype first, as an optional submission-review assistant once actual creator submissions are available. Keep the Trybe and Meta pilot independent of Jev. Its value would be reducing repetitive review, not producing content or establishing which ads will profitably acquire members. Annabel wants to avoid becoming the manual coordinator of a large creator program.

## What was reviewed

Read the automatically generated English transcripts of both supplied videos. This was transcript review, not a frame-by-frame audiovisual evaluation or an independent reproduction of their demos.

- [Jev is HERE. How to use it](https://www.youtube.com/watch?v=4mTLpuQpB80): classification explanation around 3:12; email demo around 6:20; clip-selection demo at [24:02](https://www.youtube.com/watch?v=4mTLpuQpB80&t=1442s). The speaker describes a transcription step followed by scoring candidate moments. The same speaker describes a trading experiment that performed poorly around 22:54. These demos are not evidence of profitable ad prediction.
- [JEV: How It Works and What You Can Build](https://www.youtube.com/watch?v=o1CogAtWdBk): categories, scores and yes/no-style outputs explained from [5:19](https://www.youtube.com/watch?v=o1CogAtWdBk&t=319s); inbox and comment routing discussed from [13:04](https://www.youtube.com/watch?v=o1CogAtWdBk&t=784s). Translating that pattern into creator-submission review is a proposed use case, not a demonstrated BetterBrain result.

## Verified product boundaries

Jev is TypeSafe AI's structured decision model. It receives supplied information and predefined questions and returns choices, scores and probabilities. Applications execute actions; Jev supplies judgments. [TypeSafe introduction](https://docs.typesafe.ai/introduction), [Vercel integration explanation](https://vercel.com/i/jev-agent-control).

The current Jev 1.13 documentation says input is text only, with no direct image, audio or video input. A separate transcription or vision step must prepare the evidence. Pricing is $0.042 per million input tokens with output tokens free. Example: 1,000 evaluations containing 2,000 input tokens each would cost $0.084 for Jev inference alone; exclude transcription, other models, hosting and integration. [Model specification](https://docs.typesafe.ai/models).

Structured output does not ensure a correct decision. TypeSafe documents failures involving arithmetic, dates, literal wording, irrelevant context and adversarial input. Arithmetic, contract dates and payouts belong in ordinary code. Its confidence statistic describes the returned distribution; it is not a measured probability that an ad will convert. [Known limitations](https://docs.typesafe.ai/model-jaggedness/jev-1.13), [Confidence](https://docs.typesafe.ai/confidence).

## Narrow proposed workflow

Creator submits in Trybe → authorized export of content/brief → separate transcription → Jev tags and flags → human watches and approves in Trybe → Meta ad test → internal business outcome review.

No native Trybe–Jev connection or Trybe API/webhook availability was established. First test can use a manually prepared review sheet. Any production connection needs separate verification. Trybe already advertises creative tagging, so avoid duplicating a feature it handles adequately.

Useful bounded questions:

- Which approved content category fits: service demonstration, member experience, expert explanation, objection response, or other?
- Does the spoken script explain the agreed next step?
- Does the wording appear to depart from BetterBrain's supplied approved-claims sheet and warrant specialist review?
- Which of several timestamped transcript excerpts most clearly answers a specific customer question?

These are suggestions for human review. Transcript-only inspection cannot assess visual execution, on-screen disclosures, sound quality, editing or whether statements are supported by the actual service experience. No automatic clinical-claim clearance, rejection, payout or ad-spend decisions are proposed. Keep patient information out of the experiment.

## Smallest useful test

Use 30–50 authorized scripts or submissions, including incomplete and ambiguous examples. Have BetterBrain's reviewer label them first. Tune on one portion and compare on a separate untouched portion against the existing process, Trybe's built-in tools and a general-purpose model where useful.

Measure review minutes saved, correct tags, unnecessary flags and missed important issues. Retain human approval for every ad. A suggested operational success target is a meaningful reduction in review time without worse decisions; define the acceptable error tradeoff with the reviewer before testing. This sample can establish feasibility, not certify reliability for autonomous approvals.

Keep the feature only if the saved work justifies integration and maintenance. A small model bill does not make the surrounding workflow free. No measured Jev advantage for BetterBrain has yet been established.
