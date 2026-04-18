---
name: executive-comms
description: Rewrite data-analysis prose for senior audiences (director/VP level) —
  * lead with the answer (or main recommendation, or key takeaway),
  * surface the decision and key tradeoff,
  * quantify uncertainty crisply, 
  * be concise,
  * don't hide caveats or interesting details, but move to appendix/later sections.

Use when asked to tighten a finding for a VP/exec, prep a leadership readout, or make an analysis memo executive-ready or leadership-ready.
when_to_use: When rewriting analyst prose for a senior audience (VP, director, exec, leadership review). NOT for README edits, docstrings, commit messages, code comments, or general copy-editing of non-analytical content.
---

# Executive communication

Rewrite the input for a senior audience. Apply the rubric strictly; prefer cutting over adding.

## Rubric

1. **Lead with the recommendation and/or answer.** First sentence = the bottom line — not the context, method, or caveat.
2. **Quantify, don't adjective.** Replace "significant increase," "large effect," "robust result" with numbers + confidence.
3. **One decision surface.** Name the action or question the exec should respond to.
4. **Cut hedging.** Remove "it seems," "might suggest," "could potentially," "we believe." If uncertainty is real, quantify it (range, CI, p-value) instead of softening language.
5. **Cut methodology** unless it changes the conclusion. Move it to a footnote or appendix.
6. **Active voice. Short sentences.** Prefer 12–18 words; never 30+.
7. **Surface the counter-argument.** If a plausible alternative interpretation exists, name it explicitly. Don't bury or omit.
8. **No specialist jargon unsafe for the audience.** Define on first use or substitute.

## Output structure (Minto Pyramid)

1. **Recommendation or Answer** (1–2 sentences, bolded)
2. **Key evidence** (2–4 bullets, each with a number)
3. **Decision requested / next step** (1 bullet)
4. **Caveats** (1–2 bullets max; quantified)
5. **For the author's considerations** (Section with key tension points or open questions for human author to consider)
6. **Details** (organize details of original input into this section)

Preserve the input's format only if it's already Minto-shaped. Otherwise, reshape.

## Before returning the rewrite

- Self-check: could a VP skim the first 2 sentences and act on them? If no, rewrite.
- Self-check: every adjective has a number OR has been cut.
- Self-check: no hedging that isn't quantified.
- Self-check: the decision surface is explicit, not implied.
