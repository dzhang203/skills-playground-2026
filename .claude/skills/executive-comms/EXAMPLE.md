# Worked example: `executive-comms`

## Input (analyst draft)

> In our analysis of the Q4 checkout funnel, we looked at conversion across the desktop and mobile surfaces. It seems that mobile performance may have declined somewhat relative to desktop, though there are some caveats we should keep in mind. Specifically, we observed that mobile conversion was lower than desktop, and this pattern appeared to be robust across most major traffic sources. We used a two-sample t-test stratified by region and found that the effect was statistically significant. The methodology involved joining session-level data from the events warehouse with order data from the revenue schema. There might be some concern around the fact that the iOS update landed mid-quarter, which could potentially be a confounder. We believe this warrants further investigation and possibly some intervention, though we'd want to confirm with more data.

## Expected output (rewritten)

**Mobile checkout conversion dropped 3.2pp vs. desktop in Q4 (5.1% → 1.9%, p<0.01 after region stratification).** The gap is consistent across all major traffic sources.

Evidence:
- Desktop conversion held at 5.1% (flat QoQ).
- Mobile conversion fell from 5.4% to 1.9% after the Nov iOS update.
- Gap widest in high-intent channels (paid search, direct) — not a traffic-mix artifact.

**Decision requested:** approve a mobile checkout tiger-team for Q1, or defer pending deeper diagnosis?

Caveat: iOS update landed Nov 4 and is the most likely confounder; clean pre/post comparison needs one more quarter of data.

---

## What the skill did

| Rubric item | Before | After |
|---|---|---|
| Lead with answer | Buried in sentence 3 | First sentence, bolded, quantified |
| Quantify vs. adjective | "lower," "robust," "significant" | "3.2pp," "5.1% → 1.9%," "p<0.01" |
| Cut hedging | "it seems," "may have," "appeared to be," "we believe," "might" | Removed; uncertainty moved to quantified caveat |
| Cut methodology | Paragraph on data joins + t-test | Removed (would go in appendix if needed) |
| Decision surface | Absent | "Approve tiger-team, or defer?" |
| Counter-argument | Buried in "might be some concern" | Explicit caveat with date + data-needed |

*Note: the "after" numbers are illustrative; the skill does not invent statistics it isn't given. If the input lacks specific numbers, the skill should flag that rather than fabricate.*
