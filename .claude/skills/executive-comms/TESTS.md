# Tests for `executive-comms`

Run each section in a fresh Claude Code session from the repo root.

## 1. Trigger prompts (should auto-invoke)

- [ ] "Tighten this paragraph for our VP: [paste analyst prose]"
- [ ] "Polish this doc for senior leads"
- [ ] "Make this analysis executive-ready."
- [ ] "Rewrite this doc for a senior audience."
- [ ] "Lead with the answer and cut the hedging in this: [prose]"
- [ ] "Polish this readout for the leadership review."

## 2. False-positive prompts (should NOT invoke)

- [ ] "Edit this README for clarity."
- [ ] "Polish this docstring."
- [ ] "Rewrite this commit message."
- [ ] "Rewrite this message and make it better."
- [ ] "Clean up this code comment."
- [ ] "Make this message sound less formal."

## 3. Substitution checks (same prompt, with vs without the skill loaded)

Use `EXAMPLE.md` or a real draft. For each, compare:

- [ ] **Are the first few sentences executive-ready**: → without: difficult for execs to grok and action on first few sentences; with: easy for execs to grok and action on first few sentences
- [ ] **Hedging-heavy input** → without: preserves qualifiers; with: quantifies or cuts them, leads with the answer.
- [ ] **Methodology-heavy input** → without: retains method paragraphs; with: demotes method, promotes finding.
- [ ] **Missing decision surface** → without: mirrors input; with: names the action/question.

To run "without": either rename the skill dir temporarily (`executive-comms` → `_executive-comms`) or set `disable-model-invocation: true` in frontmatter and don't explicitly invoke.

## 4. Coherence / sanity checks

- [ ] Description ↔ body: does the body deliver the 8-point rubric the description promises?
- [ ] Size: SKILL.md stays under ~500 lines (currently well under).
- [ ] No always-on content leaking in (anything in the body that applies to *all* writing, not just exec comms, belongs in AGENTS.md).
