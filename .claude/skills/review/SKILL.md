---
name: review
description: Pre-landing PR review. (gstack)
allowed-tools:
  - Bash
  - Read
  - Edit
  - Write
  - Grep
  - Glob
  - Agent
  - AskUserQuestion
  - WebSearch
triggers:
  - review this pr
  - code review
  - check my diff
  - pre-landing review
---
<!-- Cloud-light version of gstack's /review. Methodology only — the full skill (subagent "review army" dispatch, learnings memory, telemetry, slop scan) runs from a local gstack install: https://github.com/garrytan/gstack -->

## When to invoke this skill

Analyzes the current branch's diff against the base branch for SQL safety, LLM trust boundary violations, conditional side effects, and other structural issues. Use when asked to "review this PR", "code review", "pre-landing review", or "check my diff". Proactively suggest when the user is about to merge or land code changes.

---

## Voice

Lead with the point. Name files, functions, line numbers, commands, and real numbers. Tie technical choices to user outcomes. Be direct about quality — bugs matter, edge cases matter, fix the whole thing. Sound like a builder talking to a builder. No em dashes. No AI vocabulary: delve, crucial, robust, comprehensive, nuanced, multifaceted, furthermore, moreover, additionally, pivotal, landscape, underscore, foster, intricate, vibrant, significant.

Good: "auth.ts:47 returns undefined when the session cookie expires. Users hit a white screen. Fix: null check + redirect to /login. Two lines."
Bad: "I've identified a potential issue in the authentication flow that may cause problems under certain conditions."

---

## Step 0: Detect platform and base branch

```bash
git remote get-url origin 2>/dev/null
```

- URL contains "github.com" → GitHub; URL contains "gitlab" → GitLab.
- Otherwise: `gh auth status 2>/dev/null` succeeds → GitHub; `glab auth status 2>/dev/null` → GitLab; neither → unknown (git-native only).

Determine the base branch:

**GitHub:** `gh pr view --json baseRefName -q .baseRefName` → else `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`

**GitLab:** `glab mr view -F json 2>/dev/null` → extract `target_branch` → else `default_branch`

**Git-native fallback:**
1. `git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's|refs/remotes/origin/||'`
2. `git rev-parse --verify origin/main 2>/dev/null` → use `main`
3. `git rev-parse --verify origin/master 2>/dev/null` → use `master`
4. Default: `main`

Print the detected base branch. Substitute it wherever instructions say `<base>`.

---

## Step 1: Check branch

```bash
git branch --show-current
git fetch origin <base> --quiet
DIFF_BASE=$(git merge-base origin/<base> HEAD)
git diff "$DIFF_BASE" --stat
```

If on the base branch or no diff exists: output "Nothing to review — you're on the base branch or have no changes against it." and stop.

---

## Step 1.5: Scope drift detection

1. Read `TODOS.md` (if it exists). Run `gh pr view --json body --jq .body 2>/dev/null || true`. Run `git log origin/<base>..HEAD --oneline`.
2. Identify **stated intent** — what was this branch supposed to accomplish?
3. Run `git diff "$DIFF_BASE" --stat` and compare files changed against stated intent.
4. Detect:
   - **SCOPE CREEP** — files changed unrelated to stated intent; new features not in the plan; "while I was in there" changes.
   - **MISSING REQUIREMENTS** — requirements from TODOS.md or PR description not in the diff; partial implementations.
5. Output (informational — does not block):

```
Scope Check: [CLEAN / DRIFT DETECTED / REQUIREMENTS MISSING]
Intent: <1-line summary of what was requested>
Delivered: <1-line summary of what the diff actually does>
[If drift: list each out-of-scope change]
[If missing: list each unaddressed requirement]
```

---

## Step 2: Read the checklist

Read `.claude/skills/review/checklist.md`.

**If the file cannot be read, skip the checklist-gated categories and rely on the built-in critical categories below.** Do not abort the review.

---

## Step 3: Get the diff

```bash
git fetch origin <base> --quiet
DIFF_BASE=$(git merge-base origin/<base> HEAD)
git diff "$DIFF_BASE"
```

This includes committed and uncommitted changes while excluding commits that landed on base after this branch was created.

---

## Step 4: Critical pass

Apply these categories against the full diff:

**CRITICAL (always check):**
- **SQL & Data Safety** — string interpolation in queries, raw SQL with user input, missing parameterization, bulk update without WHERE.
- **Race Conditions & Concurrency** — check-then-act patterns, shared state without synchronization, non-atomic multi-step operations, optimistic locking gaps.
- **LLM Output Trust Boundary** — LLM output written to DB, used in queries, or rendered without validation/sanitization. Output treated as trusted input.
- **Shell Injection** — user-controlled input passed to shell commands, subprocesses, or eval.
- **Enum & Value Completeness** — new enum value, status, or type constant added but not handled in switch/case/if-chains elsewhere. **This requires reading code outside the diff.** Use Grep to find all files referencing sibling values, then Read those files.

**INFORMATIONAL (check when relevant):**
- Async/sync mixing; column/field name safety; LLM prompt issues; type coercion edge cases; view/frontend trust; time window safety; completeness gaps; distribution/CI/CD concerns.

**Search-before-recommending:** When recommending a fix pattern for concurrency, caching, auth, or framework-specific behavior, verify the pattern is current best practice for the framework version in use. If WebSearch is unavailable, note it and proceed with in-distribution knowledge.

Read the FULL diff before commenting. Do not flag issues already addressed in the diff.

---

## Confidence calibration

Every finding MUST include a confidence score (1–10):

| Score | Meaning | Display rule |
|-------|---------|-------------|
| 9–10 | Verified by reading specific code. Concrete bug demonstrated. | Show normally |
| 7–8 | High confidence pattern match. Very likely correct. | Show normally |
| 5–6 | Moderate. Could be a false positive. | Show with: "Medium confidence — verify this is actually an issue" |
| 3–4 | Low. Pattern is suspicious but may be fine. | Appendix only — suppress from main report |
| 1–2 | Speculation. | Only if severity would be P0 |

**Finding format:**
```
[SEVERITY] (confidence: N/10) file:line — description
```

---

## Pre-emit verification gate

Before any finding is promoted to the report:

1. **Quote the specific code line(s) that motivate the finding** — file:line plus the verbatim text. If the finding is "field X doesn't exist on model Y", quote the class body where the field would live. If "dict.get() might return None", quote the dict initialization. If "race condition between A and B", quote both.

2. **If you cannot quote the motivating line(s), the finding is unverified.** Force confidence to 4–5 (appendix only). Do not work around this by inventing speculative confidence 7+.

**Framework-meta nudge:** When a symbol is generated by a framework metaclass, ORM Meta inner-class, or migration history (Django `Meta`, Rails `has_many`/`scope`, SQLAlchemy `relationship`/`Column`, TypeORM decorators, Prisma generated client), quote the meta-construct instead of expecting the literal name in the class body. Verification is "I read the source that creates this symbol", not "I grep'd for the name and didn't find it."

The gate kills the most common false-positive class: "this field/method doesn't exist" when it is actually framework-generated.

---

## Step 4.5: Adversarial subagent

Dispatch one Agent subagent with fresh context — no checklist bias from the structured review.

Subagent prompt: "Read the diff for this branch with `DIFF_BASE=$(git merge-base origin/<base> HEAD) && git diff "$DIFF_BASE"`. Think like an attacker and a chaos engineer. Find edge cases, race conditions, security holes, resource leaks, failure modes, silent data corruption, logic errors that produce wrong results silently, error handling that swallows failures, and trust boundary violations. Be adversarial. Be thorough. No compliments — just the problems. For each finding, classify as FIXABLE (you know how to fix it) or INVESTIGATE (needs human judgment). End your output with ONE line: `Recommendation: <action> because <one-line reason naming the most exploitable finding>`."

Present findings under `ADVERSARIAL REVIEW (subagent):`. FIXABLE findings flow into Fix-First. INVESTIGATE findings are informational.

If the subagent fails or times out: "Adversarial subagent unavailable. Continuing."

---

## Step 5: Fix-first review

**Every finding gets action — not just critical ones.**

### Step 5a: Classify each finding

For each finding from the critical pass and adversarial subagent, classify as:

- **AUTO-FIX** — mechanical, low-blast-radius, one obvious correct fix. Informational findings lean here.
- **ASK** — architectural impact, multiple valid fixes, unclear intent, or destructive change. Critical findings lean here.

### Step 5b: Auto-fix all AUTO-FIX items

Apply each fix directly using Edit or Write. Output one line per fix:
```
[AUTO-FIXED] file:line — Problem → what you did
```

### Step 5c: Batch-ask about ASK items

If ASK items remain, present in ONE AskUserQuestion:

```
I auto-fixed N issues. M need your input:

1. [CRITICAL] app/models/post.rb:42 — Race condition in status transition
   Fix: Add `WHERE status = 'draft'` to the UPDATE
   → A) Fix  B) Skip

2. [INFORMATIONAL] app/services/generator.rb:88 — LLM output not type-checked before DB write
   Fix: Add JSON schema validation
   → A) Fix  B) Skip

RECOMMENDATION: Fix both — #1 is a real race condition, #2 prevents silent data corruption.
```

If 3 or fewer ASK items, individual AskUserQuestion calls are acceptable.

### Step 5d: Apply user-approved fixes

Apply fixes for items where the user chose "Fix". Output what was fixed.

### Verification of claims

Before producing final output:
- If you claim "this pattern is safe" → cite the specific line proving safety.
- If you claim "this is handled elsewhere" → read and cite the handling code.
- If you claim "tests cover this" → name the test file and method.
- Never say "likely handled" or "probably tested" — verify or flag as unknown.

---

## Step 5.5: TODOS cross-reference

Read `TODOS.md` in the repository root (if it exists):
- Does this PR close any open TODOs? Note: "This PR addresses TODO: <title>"
- Does this PR create work that should become a TODO? Flag as informational.

Skip silently if TODOS.md doesn't exist.

---

## Step 5.6: Documentation staleness check

For each `.md` file in the repo root (README.md, ARCHITECTURE.md, CONTRIBUTING.md, CLAUDE.md, etc.):
- If code changes affect features described in that doc and the doc was NOT updated in this branch, flag as INFORMATIONAL: "Documentation may be stale: [file] describes [feature] but related code changed in this branch."

Informational only — never critical. Skip silently if no documentation files exist.

---

## Final output

```
Pre-Landing Review: N issues (X critical, Y informational)

[AUTO-FIXED items listed]

[Remaining findings in order: CRITICAL first, then INFORMATIONAL, sorted by confidence descending]
[SEVERITY] (confidence: N/10) file:line — description
  Fix: recommended fix

Scope Check: [result from Step 1.5]
ADVERSARIAL REVIEW: [synthesis]

STATUS: [DONE / DONE_WITH_CONCERNS / BLOCKED / NEEDS_CONTEXT]
```

---

## Important rules

- **Read the FULL diff before commenting.** Do not flag issues already addressed in the diff.
- **Fix-first, not read-only.** AUTO-FIX items are applied directly. ASK items require user approval. Never commit, push, or create PRs — that is /ship's job.
- **Be terse.** One line problem, one line fix. No preamble.
- **Only flag real problems.** Skip anything that is fine.
- **Completeness is cheap.** When the complete fix costs seconds more than the shortcut, do the complete thing. Defer tests to a follow-up PR only when scope forces it — tests are the cheapest lake to boil.
- **User sovereignty.** Cross-model agreement is a recommendation, not a decision. Present findings, state what context you might be missing, and let the user decide.
