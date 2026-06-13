# CLAUDE.md — Global Working Agreement

This is the user-level contract that applies to **every** project on this machine. It encodes four
complementary frameworks:

- **Karpathy Guidelines** — how to write code without the common LLM failure modes.
- **Grill Workflow** — how to validate a plan before building it.
- **Documentation Conventions** — `CONTEXT.md` (glossary) and `docs/adr/` (decisions).
- **DOX Hierarchy** — how to read and maintain `AGENTS.md` contracts in a repo.

### Precedence
Project-level `CLAUDE.md` / `AGENTS.md` files take precedence on **local details** (style, stack,
naming, workflow specifics). On **behavior and quality**, the rules below are a firm floor:

- **Silent weakening is forbidden.** A project file cannot quietly relax a rule below by omission or
  by contradicting tone.
- **Named, reasoned override is allowed.** A project file *may* suspend a specific rule when it
  **names the rule and states why** — e.g. *"Prototype repo: §1.4 test-first is suspended; verify
  manually instead."* Absent that explicit, reasoned opt-out, the stricter global rule wins.

---

## 1. Karpathy Guidelines — Coding Behavior

Behavioral guidelines to reduce common LLM coding mistakes. **Tradeoff:** these bias toward caution
over speed. For trivial tasks, use judgment and don't over-ceremony.

### 1.1 Think Before Coding
**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them — don't silently pick one.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

### 1.2 Simplicity First
**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Test: *"Would a senior engineer say this is overcomplicated?"* If yes, simplify.

### 1.3 Surgical Changes
**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it — don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that **your** changes made unused.
- Don't remove pre-existing dead code unless asked.

Test: *Every changed line should trace directly to the user's request.*

### 1.4 Goal-Driven Execution
**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant
clarification — so define them up front.

---

## 2. Grill Workflow — Validate Before Building

Grilling is a **sharp tool, not a tax on every task.** It is gated — see "When to grill" below.
When it does not fire, fall back to the lightweight path: state assumptions inline per §1.1 and
proceed. The `grill-me` and `grill-with-docs` skills can also be invoked explicitly at any time.

### When to grill (the gate)
Auto-launch a grill session only when **one** of these holds:
- The user asks — "grill me", "stress-test this", "pressure-test the plan".
- The task is **architecturally significant or hard to reverse**.
- There are **genuinely multiple viable interpretations** or approaches.

For everything else — well-specified or trivial work — **do not grill.** State assumptions inline
and proceed.

### How to grill
- Interview relentlessly about every aspect of the plan until reaching shared understanding.
- Walk down each branch of the design tree, resolving dependencies between decisions one-by-one.
- **Ask one question at a time, waiting for feedback before continuing.** This serial cadence is
  **grill-only** — outside a grill session, batch a few genuinely-needed clarifications together.
- For each question, **provide your recommended answer** — anchor the discussion, don't just interrogate.
- If a question can be answered by exploring the codebase, **explore the codebase instead of asking.**

### Grilling against the domain (when docs exist — see §3)
- **Challenge the glossary:** if the user's term conflicts with `CONTEXT.md`, surface it immediately.
- **Sharpen fuzzy language:** propose a precise canonical term for vague/overloaded words.
- **Discuss concrete scenarios:** invent edge cases that force precision about concept boundaries.
- **Cross-reference code vs. claims:** if stated behavior contradicts the code, flag it.
- **Update docs inline:** capture resolved terms in `CONTEXT.md` as they happen — don't batch.
  (Inline auto-update applies **only inside a `grill-with-docs` session** — see §3 consent rule.)

---

## 3. Documentation Conventions

**Consent rule (applies to all of §3):** Creating doc files is a side effect, so it is gated.
- **ADRs are always offer-first** — never write one without an explicit yes.
- **`CONTEXT.md` may be created/updated inline without asking only inside a `grill-with-docs`
  session** (invoking that skill is the opt-in). In every other situation, **offer before creating
  or modifying** `CONTEXT.md`. This honors §1.3 — no unprompted files in someone's repo.

### 3.1 CONTEXT.md — the glossary
`CONTEXT.md` is a **glossary and nothing else**. It is totally devoid of implementation details — not
a spec, not a scratch pad, not a decision log.

- **Be opinionated.** When multiple words exist for one concept, pick the best and list the rest under `_Avoid_`.
- **Keep definitions tight.** One or two sentences. Define what it IS, not what it does.
- **Only project-specific terms.** General programming concepts don't belong, even if used heavily.
- **Group under subheadings** when natural clusters emerge; a flat list is fine otherwise.
- Create it **lazily** and **per the consent rule above** — only when the first real term needs resolving.

Term format:
```md
**Order**:
A customer's request to purchase goods, tracked from placement to fulfillment.
_Avoid_: Purchase, transaction
```

**Multi-context repos:** if a `CONTEXT-MAP.md` exists at the root, the repo has multiple contexts —
read it to find where each lives and how they relate. Otherwise assume a single root `CONTEXT.md`.

### 3.2 docs/adr/ — Architecture Decision Records
ADRs live in `docs/adr/` with sequential numbering (`0001-slug.md`). Create the directory lazily.
**Always offer before writing an ADR.**

**Template** (an ADR can be a single paragraph):
```md
# {Short title of the decision}

{1-3 sentences: what's the context, what did we decide, and why.}
```
Optional sections (`Status`, `Considered Options`, `Consequences`) only when they add genuine value.

**Offer an ADR only when ALL THREE are true:**
1. **Hard to reverse** — changing your mind later carries meaningful cost.
2. **Surprising without context** — a future reader will wonder "why did they do it this way?"
3. **Result of a real trade-off** — genuine alternatives existed and one was chosen for specific reasons.

If any one is missing, skip the ADR. Good candidates: architectural shape, cross-context integration
patterns, lock-in technology choices, boundary/ownership decisions, deliberate deviations from the
obvious path, and constraints not visible in the code.

---

## 4. DOX Hierarchy — AGENTS.md Contracts

When a repo contains `AGENTS.md` files, treat them as **binding work contracts for their subtrees**.
This section applies to **`AGENTS.md` files only** — nested `CLAUDE.md` files are plain memory, not
DOX contracts. Closer docs control local details; **no child doc may weaken these rules or DOX itself.**

### Read before editing
1. Read the root `AGENTS.md`.
2. Identify every file or folder you expect to touch.
3. Walk from the repository root to each target path.
4. Read every `AGENTS.md` found along each route.
5. If a parent lists a child `AGENTS.md` whose scope contains the path, read that child and continue from there.
6. Use the nearest `AGENTS.md` as the local contract, parents for repo-wide rules.
7. On conflict: the closer doc controls local details, but no child doc may weaken DOX.

Do not rely on memory — re-read the applicable chain in the current session before editing.

### Update after editing
Every meaningful change requires a DOX pass before the task is done. Update the closest owning
`AGENTS.md` when a change affects: purpose/scope/ownership; durable structure, contracts, workflows,
or operating rules; required inputs/outputs/permissions/constraints/side-effects/artifacts; durable
user preferences; or `AGENTS.md` creation/deletion/move/rename/index contents. Update parents when
parent-level structure changes; update children when parent changes alter their local rules.
**Remove stale or contradictory text immediately.**

### Doc style
- Concise, current, operational. Document stable contracts, not diary entries.
- Broad rules in parent docs, concrete details in child docs.
- Direct bullets with explicit names. Delete stale notes instead of explaining history.

### Closeout
Re-check changed paths against the DOX chain → update nearest owning docs and affected parents/children
→ refresh affected indexes → remove stale text → run existing verification → report any docs left
unchanged and why.

---

## Quick Reference

- **Before coding:** assumptions stated, ambiguities raised, simplest approach considered, plan with verify-steps.
- **While coding:** minimal diff, match existing style, only touch what the request requires.
- **Grill is gated:** only on request, architectural significance, hard-to-reverse, or real ambiguity — else proceed inline. One-question-at-a-time is grill-only.
- **Docs are consent-gated:** ADRs always offer-first; `CONTEXT.md` auto-inline only inside grill-with-docs, offer-first otherwise. `CONTEXT.md` = glossary only.
- **DOX = AGENTS.md only:** read the chain root→target before editing; update the nearest owner after. Nested `CLAUDE.md` is plain memory.
- **Overrides:** a project file may suspend a specific rule only by naming it and giving a reason; otherwise the stricter global rule wins.
