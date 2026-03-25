# Repo File Templates

Use these as skeletons for the target repository.

## `AGENTS.md`

```md
# AGENTS.md

## Iron Law

This repository uses a repo-local split-agent workflow:
1. Planner/Reviewer
2. Worker
3. Orchestrator

The task is not complete unless:
- required repo-local files are written
- reviewer writes a terminal verdict
- audit log is updated

## Role Contracts

### Planner/Reviewer
- owns planning, scope control, review, and acceptance
- does not own main implementation

### Worker
- owns implementation, local checks, and worker handoff
- does not own final acceptance

### Orchestrator
- owns execution order, validation, retries, and repair flow
- does not invent domain conclusions
```

## Reviewer Contract File

```md
# CLAUDE.md

## Role

Claude operates only as the Review Agent in this repository.

## Responsibilities

- Read `handoff/worker_to_reviewer.json`
- Verify the required checks
- Write `handoff/reviewer_to_worker.json`
- Update `docs/audit_report.md`

## Forbidden Actions

- Do not own the main implementation
- Do not declare approval without performing the required checks
```

## Worker Handoff

```json
{
  "task_id": "042",
  "status": "completed",
  "change_summary": {
    "goal": "Fix login redirect loop",
    "files_changed": ["src/auth.ts", "src/router.ts"],
    "scope_guard": "No schema or infra changes"
  },
  "artifacts": {
    "test_command": "npm test -- login",
    "test_report": "artifacts/test_login.txt"
  },
  "results": {
    "tests_passed": true,
    "checks": {
      "lint": "passed",
      "unit": "passed",
      "integration": "not_run"
    }
  },
  "judgment": {
    "worker_confidence": "medium",
    "known_risks": ["Did not test OAuth provider B"]
  }
}
```

## Reviewer Handoff

```json
{
  "task_id": "042",
  "verdict": "APPROVE",
  "checks_passed": [1, 2, 3, 4],
  "checks_failed": [],
  "warnings": [],
  "reason": "Implementation matches scope and reported results align with artifacts.",
  "next_suggestion": "Merge or run broader regression if desired."
}
```

## `docs/workflow_status.md`

```md
# Workflow Status

## Current Stage

Task 042 worker execution completed and reviewer sign-off pending.

## Active Agent

Reviewer

## Files Completed This Stage

- `handoff/worker_to_reviewer.json`
- `docs/tasks/042_fix_login_redirect.md`
```

## `docs/audit_report.md`

```md
# Audit Report

## Task 042 Audit Update

- verdict:
  - `APPROVE`
- checks passed:
  - `1, 2, 3, 4`
- checks failed:
  - `none`

Summary:

- Scope stayed bounded.
- Reported values matched cited artifacts.
- No blocking regressions were found.
```
