# gstack cloud-light skills

Self-contained, distilled versions of selected [gstack](https://github.com/garrytan/gstack)
skills, committed to this repo so they work in **Claude Code on the web** (cloud sessions)
with **zero install** — no Bun, no headless browser, no global gstack required.

## Why these exist

gstack's real skills assume a global install (`~/.claude/skills/gstack/` with its `bin/`
scripts, config, telemetry, and learnings store). Cloud sandboxes don't have that, and
gstack's installer is Bun-based, which doesn't run reliably behind the cloud security proxy.
So instead of vendoring the coupled originals, these are clean reimplementations that keep
the **methodology** and drop the runtime wiring.

## What's included

| Skill | Source |
|-------|--------|
| `review` | gstack `/review` |
| `cso` | gstack `/cso` |
| `office-hours` | gstack `/office-hours` |
| `plan-ceo-review` | gstack `/plan-ceo-review` |
| `spec` | gstack `/spec` |
| `investigate` | gstack `/investigate` |

## Maintenance

These are a snapshot and **drift** from upstream as gstack evolves. To refresh, re-distill
from the current global install. Source of truth: https://github.com/garrytan/gstack

For the full-power skills (subagent dispatch, learnings memory, the headless browser,
`/qa`, `/ship`, `/design-*`, etc.), install gstack globally on your own machine.
