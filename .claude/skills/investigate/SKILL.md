---
name: investigate
description: Systematic debugging with root cause investigation. (gstack)
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
  - Edit
  - AskUserQuestion
  - WebSearch
triggers:
  - debug this
  - fix this bug
  - why is this broken
  - root cause analysis
  - investigate this error
---
<!-- Cloud-light version of gstack's /investigate. Methodology only — the full skill (learnings memory, browser repro tools) runs from a local gstack install: https://github.com/garrytan/gstack -->

## When to invoke this skill

Four phases: investigate, analyze, hypothesize, implement. Iron Law: no fixes without root cause.

Use when asked to "debug this", "fix this bug", "why is this broken", "investigate this error", or "root cause analysis". Proactively invoke this skill (do NOT debug directly) when the user reports errors, 500 errors, stack traces, unexpected behavior, "it was working yesterday", or is troubleshooting why something stopped working.

---

## Iron Law

**NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST.**

Fixing symptoms creates whack-a-mole debugging. Every fix that doesn't address root cause makes the next bug harder to find. Find the root cause, then fix it.

---

## Phase 1: Root Cause Investigation

Gather context before forming any hypothesis.

1. **Collect symptoms.** Read the error messages, stack traces, and reproduction steps. If the user hasn't provided enough context, ask ONE question at a time via AskUserQuestion.

2. **Read the code.** Trace the code path from the symptom back to potential causes. Use Grep to find all references, Read to understand the logic.

3. **Check recent changes.**
   ```bash
   git log --oneline -20 -- <affected-files>
   ```
   Was this working before? What changed? A regression means the root cause is in the diff.

4. **Reproduce.** Can you trigger the bug deterministically? If not, gather more evidence before proceeding.

5. **Check investigation history.** Grep for prior bug-fix commits in the same area. Recurring bugs in the same files are an architectural smell, not a coincidence.

Output at end of Phase 1: **"Root cause hypothesis: ..."** — a specific, testable claim about what is wrong and why.

---

## Phase 2: Pattern Analysis

Check if this bug matches a known pattern:

| Pattern | Signature | Where to look |
|---------|-----------|---------------|
| Race condition | Intermittent, timing-dependent | Concurrent access to shared state |
| Nil/null propagation | NoMethodError, TypeError | Missing guards on optional values |
| State corruption | Inconsistent data, partial updates | Transactions, callbacks, hooks |
| Integration failure | Timeout, unexpected response | External API calls, service boundaries |
| Configuration drift | Works locally, fails in staging/prod | Env vars, feature flags, DB state |
| Stale cache | Shows old data, fixes on cache clear | Redis, CDN, browser cache |

Also check:
- `git log` for prior fixes in the same area — recurring bugs in the same files are architectural smell
- Any TODOS or known-issues files in the repo

**External pattern search.** If the bug doesn't match a known pattern above, WebSearch for: `{framework} {generic error type}`. Sanitize first: strip hostnames, IPs, file paths, SQL, customer data. Search the error category, not the raw message. If WebSearch is unavailable, skip and continue.

---

## Phase 3: Hypothesis Testing

Before writing ANY fix, verify your hypothesis.

1. **Confirm the hypothesis.** Add a temporary log statement, assertion, or debug output at the suspected root cause. Run the reproduction. Does the evidence match?

2. **If the hypothesis is wrong.** Before forming the next hypothesis, consider searching for the error. Sanitize the error message first — strip hostnames, IPs, file paths, SQL fragments, and any proprietary data. Search only the generic error type and framework context. If the message cannot be safely sanitized, skip the search. Return to Phase 1 and gather more evidence. Do not guess.

3. **3-strike rule.** If 3 hypotheses fail, **STOP**. Use AskUserQuestion:

   ```
   3 hypotheses tested, none confirmed. This may be an architectural issue
   rather than a simple bug.

   A) Continue investigating — I have a new hypothesis: [describe]
   B) Escalate for human review — this needs someone who knows the system
   C) Add logging and wait — instrument the area and catch it next time
   ```

**Red flags — slow down if you see any of these:**
- "Quick fix for now" — there is no "for now." Fix it right or escalate.
- Proposing a fix before tracing data flow — that is guessing.
- Each fix reveals a new problem elsewhere — wrong layer, not wrong code.

---

## Phase 4: Implementation

Once root cause is confirmed:

1. **Fix the root cause, not the symptom.** The smallest change that eliminates the actual problem.

2. **Minimal diff.** Fewest files touched, fewest lines changed. Resist refactoring adjacent code.

3. **Write a regression test** that:
   - Fails without the fix (proves the test is meaningful)
   - Passes with the fix (proves the fix works)

4. **Run the full test suite.** Paste the output. No regressions allowed.

5. **If the fix touches more than 5 files,** use AskUserQuestion to flag the blast radius:

   ```
   This fix touches N files. That is a large blast radius for a bug fix.

   A) Proceed — the root cause genuinely spans these files (recommended if justified)
   B) Split — fix the critical path now, defer the rest
   C) Rethink — there may be a more targeted approach
   ```

**Scope discipline.** Confine edits to the module containing the root cause. Do not touch unrelated code. If the fix reveals a separate problem elsewhere, log it and address it in a follow-on session.

---

## Phase 5: Verification and Report

**Fresh verification.** Reproduce the original bug scenario and confirm it is fixed. This is not optional.

Run the test suite and paste the output.

Output a structured debug report:

```
DEBUG REPORT
════════════════════════════════════════
Symptom:         [what the user observed]
Root cause:      [what was actually wrong]
Fix:             [what was changed, with file:line references]
Evidence:        [test output, reproduction attempt showing fix works]
Regression test: [file:line of the new test]
Related:         [prior bugs in same area, architectural notes]
Status:          DONE | DONE_WITH_CONCERNS | BLOCKED
════════════════════════════════════════
```

---

## Completion Status

- **DONE** — root cause found, fix applied, regression test written, all tests pass.
- **DONE_WITH_CONCERNS** — fixed but cannot fully verify (e.g. intermittent bug, requires staging).
- **BLOCKED** — root cause unclear after investigation; escalate with: `STATUS`, `REASON`, `ATTEMPTED`, `RECOMMENDATION`.

Escalate after 3 failed attempts, when changes touch security-sensitive code you cannot fully reason about, or when the scope exceeds what you can verify locally.

---

## Important Rules

- **3+ failed fix attempts → STOP and question the architecture.** Wrong architecture, not a wrong hypothesis.
- **Never apply a fix you cannot verify.** If you cannot reproduce and confirm, do not ship it.
- **Never say "this should fix it."** Verify and prove it. Run the tests.
- **If the fix touches more than 5 files → AskUserQuestion** about blast radius before proceeding.
- **Think before heavy actions.** For complex refactors, state your approach before executing so the user can course-correct cheaply.
- **Dedicated tools over Bash.** Prefer Read, Edit, Grep, Glob over shell equivalents. They are faster and clearer.
