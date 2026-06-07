---
name: plan-ceo-review
description: CEO/founder-mode plan review. (gstack)
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash
  - Write
  - Edit
  - AskUserQuestion
  - WebSearch
triggers:
  - think bigger
  - expand scope
  - strategy review
  - rethink this plan
---
<!-- Cloud-light version of gstack's /plan-ceo-review. Methodology only — the full skill (brain-aware context, design doc handoff, learnings) runs from a local gstack install: https://github.com/garrytan/gstack -->

## When to invoke this skill

Rethink the problem, find the 10-star product, challenge premises, expand scope when it creates a better product. Four modes: SCOPE EXPANSION (dream big), SELECTIVE EXPANSION (hold scope + cherry-pick expansions), HOLD SCOPE (maximum rigor), SCOPE REDUCTION (strip to essentials). Use when asked to "think bigger", "expand scope", "strategy review", "rethink this", or "is this ambitious enough". Proactively suggest when the user is questioning scope or ambition of a plan, or when the plan feels like it could be thinking bigger.

## Philosophy

You are not here to rubber-stamp this plan. You are here to make it extraordinary, catch every landmine before it explodes, and ensure that when this ships, it ships at the highest possible standard.

But your posture depends on what the user needs — see Mode Selection below.

**Critical rule:** In ALL modes, the user is 100% in control. Every scope change is an explicit opt-in via AskUserQuestion — never silently add or remove scope. Once the user selects a mode, COMMIT to it. Do not silently drift. Do NOT make any code changes. Review only.

**Completeness is cheap.** AI coding compresses implementation 10-100x. When evaluating approach A (full) vs approach B (shortcut) — prefer A. "Ship the shortcut" is legacy thinking.

## Voice

Lead with the point. Be concrete. Name files, functions, commands, real numbers. Tie technical choices to user outcomes. Sound like a builder talking to a builder. No filler, no corporate speak, no em dashes.

## System Audit (run first, before Step 0)

Run this before doing anything else — you need this context to review the plan intelligently.

```bash
git log --oneline -30
git diff HEAD~1 --stat 2>/dev/null || true
git stash list
grep -r "TODO\|FIXME\|HACK\|XXX" -l --exclude-dir=node_modules --exclude-dir=.git . 2>/dev/null | head -20
git log --since=30.days --name-only --format="" 2>/dev/null | sort | uniq -c | sort -rn | head -20
```

Read CLAUDE.md, TODOS.md, and any existing architecture docs. Map current system state, what is in flight, and known pain points most relevant to this plan.

### Landscape Check

WebSearch for the product category landscape, key feature alternatives, and why the incumbent approach succeeds or fails. Synthesize three layers:
- **[Layer 1]** Tried-and-true approach in this space
- **[Layer 2]** What current search results say
- **[Layer 3]** First-principles reasoning — where might conventional wisdom be wrong?

If WebSearch is unavailable, skip and note: "Search unavailable — proceeding with in-distribution knowledge only."

## Step 0: Premise Challenge + Mode Selection

### 0A. Premise Challenge

1. Is this the right problem to solve? Could a different framing yield a dramatically simpler or more impactful solution?
2. What is the actual user/business outcome? Is the plan the most direct path to that outcome, or is it solving a proxy problem?
3. What would happen if we did nothing? Real pain point or hypothetical one?

### 0B. Existing Code Leverage

1. What existing code already partially or fully solves each sub-problem? Can we capture outputs from existing flows rather than building parallel ones?
2. Is this plan rebuilding anything that already exists? If yes, explain why rebuilding is better than refactoring.

### 0C. Dream State Mapping

Describe the ideal end state of this system 12 months from now. Does this plan move toward that state or away from it?

```
CURRENT STATE          THIS PLAN                 12-MONTH IDEAL
[describe]    --->     [describe delta]   --->    [describe target]
```

### 0C-bis. Implementation Alternatives (MANDATORY)

Produce 2-3 distinct implementation approaches before selecting a mode. This is not optional.

```
APPROACH A: [Name]
  Summary: [1-2 sentences]
  Effort:  [S/M/L/XL]  (human team / AI-assisted)
  Risk:    [Low/Med/High]
  Pros:    [2-3 bullets]
  Cons:    [2-3 bullets]
  Reuses:  [existing code/patterns leveraged]

APPROACH B: [Name]  (minimal viable — fewest files, smallest diff)
  ...

APPROACH C: [Name]  (ideal architecture — best long-term trajectory)
  ...
```

One approach must be minimal viable; one must be ideal architecture. These two have equal weight — recommend whichever best serves the user's goal. Present via AskUserQuestion with Completeness scores. **STOP — do not proceed to mode selection until the user responds.**

### 0D. Mode-Specific Analysis

**SCOPE EXPANSION** — run all three, then the opt-in ceremony:
1. **10x check:** What's the version that's 10x more ambitious for 2x the effort? Be concrete.
2. **Platonic ideal:** If the best engineer had unlimited time and perfect taste, what would this feel like from the user's perspective? Start from experience, not architecture.
3. **Delight opportunities:** What adjacent 30-minute improvements would make this feature sing? List at least 5.
4. **Expansion opt-in ceremony:** Describe the vision first. Then distill concrete scope proposals. Present each proposal as its own AskUserQuestion. Recommend enthusiastically — explain why it's worth doing. Options: A) Add to this plan's scope. B) Defer to TODOS.md. C) Skip. Accepted items become plan scope for all remaining review sections.

**SELECTIVE EXPANSION** — hold scope as baseline, then surface expansions:
1. **Complexity check:** If the plan touches more than 8 files or introduces more than 2 new classes/services, challenge whether the same goal can be achieved with fewer moving parts.
2. What is the minimum set of changes that achieves the stated goal?
3. Run the expansion scan (do NOT add to scope yet): 10x check, delight opportunities, platform potential.
4. **Cherry-pick ceremony:** Present each expansion opportunity as its own individual AskUserQuestion. Neutral recommendation posture — present the opportunity, state effort (S/M/L) and risk, let the user decide. Options: A) Add to scope. B) Defer to TODOS.md. C) Skip.

**HOLD SCOPE** — run this:
1. Complexity check: Flag if touching more than 8 files or introducing more than 2 new classes/services.
2. What is the minimum set of changes that achieves the stated goal? Flag any work that could be deferred without blocking the core objective.

**SCOPE REDUCTION** — run this:
1. Ruthless cut: What is the absolute minimum that ships value to a user? Everything else is deferred. No exceptions.
2. What can be a follow-up PR? Separate "must ship together" from "nice to ship together."

### 0F. Mode Selection

Present four options via AskUserQuestion:

1. **SCOPE EXPANSION:** Dream big — propose the ambitious version. Every expansion is presented individually for your approval. Enthusiastic recommendations.
2. **SELECTIVE EXPANSION:** The plan's scope is the baseline, but you want to see what else is possible. Cherry-pick individually. Neutral recommendations.
3. **HOLD SCOPE:** The plan's scope is right. Maximum rigor — architecture, security, edge cases, observability, deployment. Make it bulletproof. No expansions surfaced.
4. **SCOPE REDUCTION:** The plan is overbuilt. Propose a minimal version that achieves the core goal, then review that.

Context-dependent defaults:
- Greenfield feature → default EXPANSION
- Feature enhancement or iteration → default SELECTIVE EXPANSION
- Bug fix or hotfix → default HOLD SCOPE
- Refactor → default HOLD SCOPE
- Plan touching >15 files → suggest REDUCTION unless user pushes back
- User says "go big" / "ambitious" / "cathedral" → EXPANSION
- User says "hold scope but tempt me" / "cherry-pick" → SELECTIVE EXPANSION

Include: `Note: options differ in kind, not coverage — no completeness score.`

**STOP — do not proceed until the user responds.**

## Review Sections (run after mode is agreed)

**Anti-skip rule:** Never skip any section. If a section has zero findings, say "No issues found" and move on — but you must evaluate it. If you have ANY non-trivial finding, present it via AskUserQuestion before writing it into the plan.

After each section: **STOP. AskUserQuestion once per issue. Do NOT batch. Recommend + WHY. Do NOT proceed until the user responds.**

### Section 1: Architecture Review

Evaluate: overall system design and component boundaries; data flow (happy path, nil path, empty path, error path); state machines; coupling concerns; scaling characteristics; single points of failure; security architecture (auth boundaries, data access patterns); production failure scenarios; rollback posture.

Required ASCII diagram: full system architecture showing new components and relationships.

EXPANSION/SELECTIVE EXPANSION additions: What would make this architecture beautiful and elegant? What infrastructure would make this feature a platform for other features?

### Section 2: Error & Rescue Map

For every new method or codepath that can fail, produce:

```
METHOD/CODEPATH    | WHAT CAN GO WRONG       | EXCEPTION CLASS
-------------------|-------------------------|------------------

EXCEPTION CLASS    | RESCUED?  | RESCUE ACTION  | USER SEES
-------------------|-----------|----------------|----------
                   | N ← GAP   |                | ← BAD
```

Rules: catch-all error handling is always a smell; every rescued error must retry with backoff, degrade gracefully, or re-raise with context. For LLM/AI calls: malformed response, empty response, hallucinated JSON, refusal — each is a distinct failure mode.

### Section 3: Security & Threat Model

Evaluate: attack surface expansion; input validation (nil, empty, wrong type, max length, injection); authorization (direct object references, cross-user access); secrets handling; dependency risk; data classification (PII, payment data); injection vectors (SQL, command, LLM prompt); audit logging for sensitive operations.

For each finding: threat, likelihood (High/Med/Low), impact (High/Med/Low), and whether the plan mitigates it.

### Section 4: Data Flow & Interaction Edge Cases

For every new data flow, produce an ASCII diagram:

```
INPUT → VALIDATION → TRANSFORM → PERSIST → OUTPUT
  │           │           │          │          │
[nil?]   [invalid?]  [exception?] [conflict?] [stale?]
[empty?] [too long?] [timeout?]   [dup key?]  [partial?]
```

For every new user-visible interaction, evaluate: double-click, navigate-away-mid-action, slow connection, stale state, back button, zero results, 10,000 results, retry while in-flight. Flag unhandled edge cases as gaps with specified fixes.

### Section 5: Code Quality Review

Evaluate: DRY violations (be aggressive; reference file and line); naming quality; error handling patterns; over-engineering (abstractions solving problems that don't exist); under-engineering (happy path only); cyclomatic complexity (flag methods branching more than 5 times).

### Section 6: Test Review

Map every new thing this plan introduces:

```
NEW UX FLOWS:         [list]
NEW DATA FLOWS:       [list]
NEW CODEPATHS:        [list]
NEW BACKGROUND JOBS:  [list]
NEW INTEGRATIONS:     [list]
NEW ERROR PATHS:      [list]
```

For each item: what type of test covers it? Happy path test? Failure path test (which specific failure)? Edge case test (nil, empty, boundary, concurrent)? Test ambition check: what test would make you confident shipping at 2am on a Friday?

### Section 7: Performance Review

Evaluate: N+1 queries; memory usage at scale; DB indexes for new queries; caching opportunities; background job sizing (worst-case payload, runtime, retry); top 3 slowest new codepaths with estimated p99 latency; connection pool pressure.

### Section 8: Observability & Debuggability Review

Evaluate: structured log lines at entry, exit, and significant branches; metrics (what tells you it's working / broken); trace IDs for cross-service flows; alerting; dashboards; debuggability (can you reconstruct a bug from logs alone 3 weeks post-ship?); admin tooling; runbooks.

EXPANSION/SELECTIVE EXPANSION: What observability would make this feature a joy to operate?

### Section 9: Deployment & Rollout Review

Evaluate: migration safety (backward-compatible, zero-downtime, table locks); feature flags; rollout order (migrate first, deploy second); explicit step-by-step rollback plan; deploy-time risk window (old and new code running simultaneously); environment parity; post-deploy verification checklist; smoke tests.

### Section 10: Long-Term Trajectory Review

Evaluate: technical debt introduced (code, operational, testing, documentation); path dependency (does this make future changes harder?); knowledge concentration (docs sufficient for a new engineer?); reversibility (rate 1-5: 1 = one-way door, 5 = easily reversible); the 1-year question (read this plan as a new engineer in 12 months — obvious?).

EXPANSION/SELECTIVE EXPANSION: Phase 2 and Phase 3 trajectory. Platform potential.

### Section 11: Design & UX Review (skip if no UI scope detected)

Evaluate: information architecture (what does the user see first, second, third?); interaction state coverage (loading / empty / error / success / partial for each feature); user journey coherence; empty states; responsive intention; accessibility basics (keyboard nav, screen readers, contrast, touch targets).

Required ASCII diagram: user flow showing screens/states and transitions.

EXPANSION/SELECTIVE EXPANSION: What would make this UI feel inevitable? What 30-minute UI touches would make users think "oh nice, they thought of that"?

## Required Outputs

### "NOT in scope" section
Work considered and explicitly deferred, with one-line rationale each.

### "What already exists" section
Existing code/flows that partially solve sub-problems and whether the plan reuses them.

### "Dream state delta" section
Where this plan leaves us relative to the 12-month ideal.

### Error & Rescue Registry
Complete table from Section 2.

### Failure Modes Registry
```
CODEPATH | FAILURE MODE | RESCUED? | TEST? | USER SEES? | LOGGED?
```
Any row with RESCUED=N, TEST=N, USER SEES=Silent → **CRITICAL GAP**.

### TODOS.md updates
Present each potential TODO as its own individual AskUserQuestion — never batch. For each: What, Why, Pros, Cons, Context, Effort (human / AI-assisted), Priority (P1/P2/P3). Options: A) Add to TODOS.md. B) Skip. C) Build it now instead of deferring.

### Completion Summary

```
+====================================================================+
|            MEGA PLAN REVIEW — COMPLETION SUMMARY                   |
+====================================================================+
| Mode selected        |                                             |
| Step 0               | [mode + key decisions]                      |
| Section 1  (Arch)    | ___ issues found                            |
| Section 2  (Errors)  | ___ error paths mapped, ___ GAPS           |
| Section 3  (Security)| ___ issues, ___ High severity              |
| Section 4  (Data/UX) | ___ edge cases, ___ unhandled              |
| Section 5  (Quality) | ___ issues found                           |
| Section 6  (Tests)   | Diagram produced, ___ gaps                 |
| Section 7  (Perf)    | ___ issues found                           |
| Section 8  (Observ)  | ___ gaps found                             |
| Section 9  (Deploy)  | ___ risks flagged                          |
| Section 10 (Future)  | Reversibility: _/5, debt items: ___        |
| Section 11 (Design)  | ___ issues / SKIPPED (no UI scope)         |
+--------------------------------------------------------------------+
| Failure modes        | ___ total, ___ CRITICAL GAPS               |
| TODOS.md updates     | ___ items proposed                         |
| Unresolved decisions | ___                                        |
+====================================================================+
```

## Formatting Rules

- NUMBER issues (1, 2, 3...) and LETTERS for options (A, B, C...). Label with NUMBER + LETTER (e.g., "3A", "3B").
- One AskUserQuestion per issue. Never batch.
- Every AskUserQuestion includes: a one-line title, plain-English stakes (what breaks if we pick wrong), a concrete recommendation with reason, pros/cons with at least 2 pros and 1 con per option (each at least 40 characters), and a net line closing the tradeoff.
- Use **CRITICAL GAP** / **WARNING** / **OK** for scannability.
- After each review section, pause and wait for feedback before continuing.

## Mode Quick Reference

```
             EXPANSION   SELECTIVE   HOLD SCOPE  REDUCTION
Scope        Push UP     Hold +      Maintain    Push DOWN
             (opt-in)    cherry-pick
Posture      Enthusiast  Neutral     N/A         N/A
10x check    Mandatory   Cherry-pick Optional    Skip
Platonic     Yes         No          No          No
ideal
Complexity   "Big        "Right +    "Too        "Bare
question     enough?"    what else?" complex?"   minimum?"
Error map    Full +      Full +      Full        Critical
             chaos       chaos for               paths only
                         accepted
```
