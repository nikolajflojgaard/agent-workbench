# Agent Workbench

Reusable workflow and small CLI for turning messy requests into scoped agent runs.

The workbench sits one level below `agent-orchestration-hub`: the hub decides whether a task deserves orchestration, while the workbench creates the practical run packet agents can execute from.

## What It Does

- Converts a raw request into objective, lanes, gates, artifacts, risks, and final-report scaffold
- Generates narrow agent briefs from a lane list
- Tracks one writer per file surface
- Makes validation gates explicit before release claims
- Keeps follow-up state in a compact JSON file

## Quick Start

Create a run packet from a request:

```bash
python3 scripts/agent_workbench.py create "Audit my active repos and apply safe dependency fixes" --output runs/repo-audit
```

Create one with explicit lanes:

```bash
python3 scripts/agent_workbench.py create "Ship the next skill repo" \
  --lane "Design:Map scope and acceptance criteria:read-only" \
  --lane "Build:Create repo, templates, docs:writes repo files" \
  --lane "Review:Find gaps and missing validation:read-only" \
  --output runs/skill-build
```

The command writes:

- `plan.md`
- `state.json`
- `briefs/*.md`
- `gate-checklist.md`
- `final-report.md`

## Skill Contents

- `SKILL.md` - reusable workflow instructions
- `scripts/agent_workbench.py` - run packet generator
- `templates/` - brief, state, gate, and final-report templates
- `examples/` - example workbench output
- `docs/` - generated documentation

## Safety

The CLI only creates local run files. It does not spawn agents, edit target repos, publish, push, or send messages.

The skill keeps the hub accountable for privacy, write ownership, validation, and release claims.
