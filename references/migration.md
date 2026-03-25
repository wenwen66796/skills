# Migration Guide

Use this file when moving the workflow into a new repository.

## What Stays Fixed

Keep these structural ideas unchanged:

1. Roles are explicit in repo files.
2. Worker and reviewer communicate only through handoff artifacts.
3. Orchestrator validates outputs instead of trusting narratives.
4. Reviewer writes verdict JSON before audit notes.
5. Expensive reruns are avoided when valid artifacts already exist.

## What You Must Rename

Replace source-project nouns with target-project nouns:

- `cycle_id` -> `task_id`, `change_id`, or `run_id`
- `cycle_summary.json` -> test report, benchmark summary, build report, coverage report, migration log, or other authoritative artifact
- `workflow_status.md` -> any repo-local state log
- `audit_report.md` -> review log, acceptance log, or QA report

## Minimal File Set

For a normal software repo, the smallest useful migration is:

- `AGENTS.md`
- reviewer contract file such as `CLAUDE.md`
- `scripts/loop.py`
- `handoff/worker_to_reviewer.json`
- `handoff/reviewer_to_worker.json`
- `docs/workflow_status.md`
- `docs/audit_report.md`

## Ownership Model

- Reviewer/planner:
  - defines scope
  - reviews implementation
  - decides verdict
- Worker:
  - inspects code
  - implements changes
  - runs checks
  - writes worker handoff
- Orchestrator:
  - invokes both sides
  - validates handoffs
  - retries repair flows

## Recommended Migration Order

1. Add role contracts.
2. Add handoff schemas.
3. Add workflow and audit logs.
4. Add orchestrator prompts.
5. Add validation and repair logic.
6. Run one real end-to-end task.
