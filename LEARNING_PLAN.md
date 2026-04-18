# Learning Plan: Claude Code Skills

A staged plan for learning Skills from first principles, then building three practical ones aligned to data-science work.

---

## 1. What is a Skill?

**A Skill is a lazily-loaded module of expertise** — a directory containing a `SKILL.md` (markdown + YAML frontmatter) that an agent reads on demand when your request matches the skill's `description`.

### Closest Python analogs

| Skills are like… | But… |
|---|---|
| A function | Closest. `name` + `description` is the "signature" the agent matches your request against. |
| A `.py` module you import | The loader decides *for you* whether to import, based on semantic match. |
| A playbook | Best analogy. When-to-apply criteria, checklist, references, examples — no I/O. |
| A docstring/README | In spirit: "docs the agent reads when relevant." |

### Anatomy

```
my-skill/
├── SKILL.md          # Required — frontmatter + instructions
├── TESTS.md          # Recommended — trigger/false-positive/substitution cases (§9)
├── reference.md      # Optional — progressive disclosure for deeper material
├── templates/...     # Optional — files the agent fills in or copies
└── scripts/...       # Optional — executables the agent can run
```

Example `SKILL.md`:

```yaml
---
name: critique-analysis
description: Adversarial review of a data analysis — stress-tests methods, sample sizes, claims.
when_to_use: When reviewing analytical work or peer review of statistical models.
---

# When invoked, do the following...
```

---

## 2. How Skills are invoked

**Both explicitly (`/skill-name`) and implicitly** (the agent matches your request against the `description` at session start). Frontmatter knobs:

- `disable-model-invocation: true` → only you can trigger
- `user-invocable: false` → only the agent can trigger
- Default: both work

**Implication:** the `description` is load-bearing. Front-load trigger keywords using the vocabulary you'd actually use in the request. A vague description = a Skill that never fires.

---

## 3. Where Skills live

**Author at project level (`<repo>/.claude/skills/`) by default; promote to personal (`~/.claude/skills/`) once a skill proves generic.**

| Scope | Path | Portability |
|---|---|---|
| Project | `<repo>/.claude/skills/` | Commit to git; travels with the repo |
| Personal | `~/.claude/skills/` | Machine-local; applies to every project |
| Plugin | via Claude Code plugin | Installable, namespaced |

Company-specific patterns → project-level. Generic heuristics (adversarial critique, exec polish) → personal-level once validated.

---

## 4. Portability across tools (2026 state)

**The SKILL.md format is now an open standard. Author once, both Cursor and Claude Code read it natively — no translation needed.**

As of Cursor v2.4 (Jan 2026), the Anthropic `SKILL.md` format is a shared spec hosted at [agentskills.io](https://agentskills.io), adopted by 30+ tools including Claude Code, Cursor, Codex, Copilot, Gemini CLI, VS Code, Amp, Goose. **Cursor reads directly from `~/.claude/skills/` and `.claude/skills/`** — no copying, no conversion.

| Tool | Reads SKILL.md? | Always-on file | Invocation |
|---|---|---|---|
| Claude Code | Native | `CLAUDE.md`, `AGENTS.md` | Semantic auto + `/skill-name` |
| Claude Agent SDK | Native | — | Semantic auto + explicit |
| Cursor | **Native (v2.4+)** | `AGENTS.md`, `.cursor/rules/*.mdc` | `/` menu + auto-discovery |
| Codex / Copilot / Gemini CLI | Native (agentskills.io adopters) | `AGENTS.md` | Tool-dependent |

Two related conventions:

- **`AGENTS.md` is the cross-tool always-on file.** Stewarded by the Agentic AI Foundation (Linux Foundation); ~60K repos. Replaces CLAUDE.md-vs-`.cursorrules` duplication. Both Claude Code and Cursor read it.
- **Cursor Rules (`.cursor/rules/*.mdc`)** — now for Cursor-only always-on or glob-scoped context. Not the procedural-how-to primitive anymore; that's Skills.

### Posture for a multi-tool org (yours)

- All modular instructions → **Skills in `.claude/skills/`**. Cursor reads them automatically.
- All always-on project conventions → a single **`AGENTS.md`** at the repo root.
- **`.cursor/rules/*.mdc`** only for Cursor-specific always-on behavior that isn't a procedure.

### Security caveat

Third-party skill repos have had credential-theft findings. Read every file before installing. `allowed-tools` is a foot-gun if you blind-install.

### Sources

- [Claude Code Skills docs](https://code.claude.com/docs/en/skills)
- [Cursor Skills docs](https://cursor.com/docs/skills) · [Cursor 2.4 changelog](https://cursor.com/changelog/2-4)
- [agentskills.io (open standard)](https://agentskills.io) · [AGENTS.md](https://agents.md/)

---

## 5. Skills vs alternatives

**Use a Skill when you've copy-pasted the same guidance twice and want it loaded on demand.** Otherwise:

| Alternative | Beats a Skill when… | Skill wins when… |
|---|---|---|
| **AGENTS.md / CLAUDE.md** | Always-on project rules ("we use uv, not pip") | Reference > 50 lines, or only needed sometimes |
| **Slash command** (`.claude/commands/foo.md`) | One-shot text macro — no frontmatter overhead | You want supporting files or auto-invocation |
| **Subagent** | Long, context-heavy work that shouldn't pollute main thread | Results need to land directly in current conversation |
| **MCP server** | Connecting to external systems (DBs, APIs) | Encoding *how* to use a tool — composes with MCP |
| **Plain Python script** | Deterministic transformation you'd run yourself | Agent needs to know when/how to invoke + interpret results |
| **Hook** | Event-driven automation (post-edit lint) | On-demand workflow |
| **Typing the prompt every time** | Truly one-off | Anything you've copy-pasted twice |

**Honest disadvantages:** description-driven discovery = bad description means no trigger; adds indirection (trivial one-shots are faster typed); easy to over-engineer (many "Skills" should be 5-line slash commands).

---

## 6. Designing Skills: the abstraction problem

**Don't pre-design a skill system. Recognize one unit of repeated coaching, write a thin skill, use it 5×, refine.**

Skills resist the usual abstraction-design instincts because:

- **Fuzzy signature.** Interface is natural-language `description` matched semantically — no compiler.
- **Fuzzy reuse.** "Did I write this code twice?" is Boolean; "would I have coached the agent the same way?" is judgment.
- **No composition.** Skills are flat. Multiple can load, but they don't call each other. No architecture to design.

Heuristics:
- Ask **"did I coach the agent the same way twice?"** — not "did I do the same task?"
- Right granularity = **one unit of judgment**. "Adversarial critique of stats" is one unit, even across regression/A-B test/causal triggers.
- Merge prospective skills that would always fire together. Split one with unrelated trigger contexts.
- Refactoring is cheap — no brittle callers depend on the signature.

**Working analogy:** Skills are playbooks, not functions.

---

## 7. Structure: point, don't contain

**A skill should reference existing repo/library code, not duplicate it. Inline code only when <~50 lines and only the skill uses it.**

| Pattern | When |
|---|---|
| Skill contains script | Tight implementation detail; skill travels standalone |
| **Skill points to repo code** (`src/causal/did.py`) | Code is owned/tested/used by humans too; skill teaches *how* to use it |
| **Skill points to external library** (statsmodels, econml) | Skill encodes idioms, gotchas, team calling conventions |

Pointing-skill example:

```markdown
## Fitting a DID model in this repo

Use `src/causal/did.py:fit_did()` (wrapper over econml). Calling convention:
- `cluster_col=` — we always cluster SEs at unit level
- pre-period inferred from `treatment_start`; don't override unless ...

Pitfalls: ...
Best-in-class example: `examples/causal/2024-q3-pricing-did.ipynb`.
```

~30 lines, enormous leverage. Source code stays in `src/`, owned and tested by humans.

---

## 8. Good vs bad Skills + diagnostics

**A skill is good iff it (a) reliably triggers in scope, (b) reliably doesn't out of scope, and (c) materially changes the output when loaded.**

### Good
- `description` uses the vocabulary of the trigger moment
- Encodes **judgment** (pitfalls, idioms, what-good-looks-like)
- Explicit when-to-use *and* when-not-to-use
- References canonical code/docs rather than re-implementing
- 1-2 concrete worked examples

### Bad
- Vague description ("review code")
- Restates things the agent already knows
- Always-on rules in disguise (belong in AGENTS.md)
- Too broad ("data analysis") — can't decide when to load
- Too narrow ("rename foo to bar") — should be a slash command
- Chatty preambles

### Diagnostics

1. **Trigger test** — 3-5 prompts you'd expect to invoke it. Fresh session. Does it load?
2. **False-positive test** — 2-3 prompts that should NOT invoke. Does it correctly skip?
3. **Substitution test** — same prompt with vs without. Meaningfully better?
4. **Description ↔ body coherence** — body deliver what description promises?
5. **Size test** — SKILL.md >500 lines without progressive disclosure? Split.
6. **Drift check** — re-read quarterly; prune dead skills (they add noise to invocation).

### Dev best practices

- Build smallest version first; iterate from real usage
- Write body first, `description` last (after you know what it does)
- Front-load trigger keywords
- Use `when_to_use` for **negative space** ("not for X")
- Prefer references over inlined content
- Skimmable body: checklists, tables, headers
- Version-control; PR-review like code

---

## 9. Development workflow

**Start minimal. Edit SKILL.md → fresh session → run TESTS.md prompts → iterate. Add infrastructure only when you feel friction.**

### Friction facts
- **Body edits** hot-reload within the current session.
- **Description / frontmatter edits** need a fresh session. → Get `description` roughly right early.
- **Substitution test** needs with-vs-without. Easiest: set `disable-model-invocation: true` and don't explicitly invoke, or rename the skill dir temporarily.

### Minimal workflow

```
.claude/skills/<name>/
├── SKILL.md
└── TESTS.md
```

`TESTS.md` is a plain checklist:

```markdown
## Trigger (should auto-invoke)
- [ ] "<representative prompt 1>"
- [ ] ...

## False positive (should NOT invoke)
- [ ] "<off-domain prompt>"

## Substitution (with vs without)
- [ ] Prompt X → without: <baseline>; with: <desired>
```

Loop: edit body → fresh session → paste prompts → tick boxes → iterate. ~5 min/cycle.

**Promotion:** once a skill passes TESTS.md, copy (or symlink) to `~/.claude/skills/` or to your work repo's `.claude/skills/`.

### Professional workflow (add when you feel pain)

On top of minimal:

- `tests/triggers.yaml`, `fixtures/`, `rubric.md`
- Python harness using the Claude Agent SDK: spawns isolated sessions, runs each trigger prompt with/without skill, LLM-as-judge scoring against rubric, blocks promotion on regression
- Pre-commit frontmatter schema check; versioned tags (`skill-name@v0.3`)
- Shared eval set of golden prompts — any new/modified skill can't regress others
- Telemetry: log real-world invocations, feed back into `triggers.yaml`

**Don't build this upfront.** Start minimal for Practice 1 and 2; add pieces only where you've hit the problem they solve.

---

## 10. Practice plan

Three skills, small → large, one per use case.

1. **Practice 1 — `executive-comms`** (use case 3). Pure-instruction skill: `SKILL.md` + `TESTS.md` + `EXAMPLE.md`. Rewrites analyst prose for senior audiences. Goal: learn the minimum viable skill. *(Scaffolded today.)*
2. **Practice 2 — `critique-analysis`** (use case 2). `SKILL.md` + `checklist.md` reference (progressive disclosure). Walks through stats pitfalls. Goal: learn supporting files + richer TESTS.md.
3. **Practice 3 — company analysis pattern** (use case 1). Query template + adaptation instructions + optional validation script. Portable to your work repo. Goal: learn pointing vs inlining, `allowed-tools`, a slice of the professional workflow.

---

## 11. Open decisions

1. **Project vs personal for playground skills** → project by default; promote later.
2. **Naming:** `executive-comms`, `critique-analysis`, `company-pattern-{x}`.
3. **Worked example per skill?** Yes — useful for learning.
4. **TESTS.md from day one?** Yes.

---

## 12. Next step

Practice 1 is scaffolded at `.claude/skills/executive-comms/`. Run its `TESTS.md` in a fresh Claude Code session to see the diagnostic loop in action, then iterate the `SKILL.md` body based on what you observe.
