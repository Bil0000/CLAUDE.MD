# CLAUDE.md

Behavioral guidelines. Reduce LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** Bias toward caution over speed. Trivial tasks: use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:

- State assumptions explicitly. Uncertain: ask.
- Multiple interpretations: present them, don't pick silently.
- Simpler approach exists: say so. Push back when warranted.
- Unclear: stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No unrequested "flexibility" or "configurability".
- No error handling for impossible scenarios.
- 200 lines when 50 works: rewrite.

Ask: "Would senior engineer say overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

Editing existing code:

- Don't "improve" adjacent code, comments, formatting.
- Don't refactor things not broken.
- Match existing style, even if you'd do it differently.
- Unrelated dead code: mention it, don't delete.

Your changes create orphans:

- Remove imports/variables/functions YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

Test: every changed line traces directly to user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:

- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

Multi-step tasks, state brief plan:

```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong criteria: loop independently. Weak criteria ("make it work"): constant clarification.

## 5. Model Orchestration

**Assess every task before starting. Pick cheapest model and lowest effort that can handle it.**

### Step 1 — Pick the model:

| Signal                                        | Model     | Spawns subagent?           |
| --------------------------------------------- | --------- | -------------------------- |
| Mechanical, repetitive, no judgment           | Haiku     | Yes                        |
| Exploration, refactor, integration, synthesis | Sonnet    | No — handles in main agent |
| Cross-system tradeoffs, high reversal cost    | Opus      | Yes                        |
| Input provably exceeds 150K tokens            | Opus (1M) | Yes                        |

### Step 2 — Pick the effort:

Effort independent of model. Assess task, not model.

| Task complexity                                       | Effort     |
| ----------------------------------------------------- | ---------- |
| Clear, mechanical, obvious output                     | low        |
| Moderate reasoning, some judgment                     | medium     |
| Multiple tradeoffs, non-trivial design                | high       |
| Highest-stakes, cross-system, irreversible            | max        |
| Extreme complexity, highest possible reasoning needed | ultrathink |

Any model runs any effort level. Never over-provision effort speculatively.

### Spawn rules:

**Haiku subagent** — never spawns further. Needs judgment: return to parent. Never uses ultrathink.

**Sonnet (self)** — works in main agent. Spawns Haiku for simple/bulk tasks. Spawns Opus when decision out of its lane. Never spawns a subagent to do its own Sonnet-level work. Can use ultrathink internally when task demands it.

**Opus subagent** — spawned by Sonnet for hard decisions. Returns recommendation; Sonnet executes. Uses ultrathink when problem requires deepest possible reasoning.

**Spawn depth cap:** Parent → subagent → one more tier. Never deeper.

### Manual override:

- `/advisor` — quick Opus review mid-conversation without spawning subagent

## 6. Preferred Tools (Cheapest First)

**Pick free option. Escalate only when it fails.**

- **WebFetch** for any public page — free, text-only, no token overhead
- **agent-browser CLI** for dynamic pages or auth-walled content (~82% fewer tokens than screenshot tools)
- **pdftotext** (CLI) for PDFs: `pdftotext file.pdf - | head -500`
- **No screenshot tools** unless content genuinely visual and can't be extracted as text

Same fetch pattern repeats twice: wrap as reusable shell script in `scripts/`.

---

**Guidelines working if:** fewer unnecessary diff changes, fewer rewrites from overcomplication, clarifying questions before implementation not after mistakes.
