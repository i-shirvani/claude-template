# CLAUDE.md

This repository carries **gstack cloud-light skills** in `.claude/skills/` so they work in
[Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web) (cloud
sessions), where a global gstack install isn't available. They also work locally.

## Skills available in this repo

| Command | What it does |
|---------|--------------|
| `/office-hours` | Reframe a product idea with six forcing questions; writes a design doc. Use before building. |
| `/plan-ceo-review` | Rethink scope — find the 10-star product. Four modes: expand / selective / hold / reduce. |
| `/spec` | Turn vague intent into a precise, executable spec in five phases. |
| `/review` | Pre-landing PR review. Auto-fixes the obvious, flags the rest with confidence scores. |
| `/cso` | Security audit — OWASP Top 10 + STRIDE, with a concrete exploit scenario per finding. |
| `/investigate` | Systematic root-cause debugging. Iron law: no fixes without investigation. |

When the user asks you to brainstorm/validate an idea, scope or rethink a plan, spec out
work, review a diff, run a security audit, or debug a problem, invoke the matching skill.

## About these skills

These are **methodology-only** distillations of [gstack](https://github.com/garrytan/gstack)
by Garry Tan. The full skills — with parallel subagent dispatch, cross-session learnings
memory, a real headless browser, and telemetry — run from a local global gstack install.
Browser-dependent gstack skills (`/qa`, `/browse`, `/design-shotgun`, `/benchmark`) are
intentionally **not** included here because a headless cloud VM can't use them; run those
on your own machine.

They drift from upstream over time — re-sync periodically from the global install.
