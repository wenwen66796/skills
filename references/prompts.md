# Prompt Templates

Use these as starting points. Replace placeholders and repo-specific terms.

## Top-Level User Prompt

```text
Use a split-agent workflow in this repository:

- Claude handles planning and review only
- Codex handles code changes, local checks, and worker handoff only
- All coordination must go through repo-local handoff files
- Reuse existing valid artifacts instead of rerunning expensive work
- Reviewer must write verdict JSON before updating the audit log
- The orchestrator must validate handoff structure and cited results
```

## Worker Prompt

```text
You are the Worker agent.

Task ID: {task_id}
Reviewer suggestion: {suggestion}

Responsibilities:
1. Inspect the repository before editing.
2. Implement only the bounded requested change.
3. Reuse existing artifacts if they already satisfy the task.
4. Run relevant local checks if available.
5. Write handoff/worker_to_reviewer.json.
6. Update docs/workflow_status.md.
7. Update docs/tasks/{task_id}_<slug>.md.

Rules:
- Do not make unrelated changes.
- Do not claim values that are not copied from cited artifacts.
- Follow AGENTS.md role contract.

Write handoff/worker_to_reviewer.json as valid JSON:
{
  "task_id": "{task_id}",
  "status": "completed | blocked | failed",
  "change_summary": {...},
  "artifacts": {...},
  "results": {...},
  "judgment": {...}
}
```

## Reviewer Prompt

```text
You are the Review Agent.

Review Task {task_id}.

Read:
- handoff/worker_to_reviewer.json
- AGENTS.md
- docs/workflow_status.md
- the artifacts cited by the worker

Responsibilities:
1. Verify scope stayed bounded.
2. Verify required files exist.
3. Verify reported values match cited artifacts.
4. Review code quality, regressions, and missing checks.
5. Write handoff/reviewer_to_worker.json first.
6. Then update docs/audit_report.md.

Write handoff/reviewer_to_worker.json as valid JSON:
{
  "task_id": "{task_id}",
  "verdict": "APPROVE | REQUEST_CHANGES | INCONCLUSIVE",
  "checks_passed": [1, 2, 3],
  "checks_failed": [],
  "warnings": ["..."],
  "reason": "One-sentence summary",
  "next_suggestion": "What Worker should do next"
}
```

## Repair Prompt

```text
Repair the missing or malformed handoff for Task {task_id}.

Do not rerun the main work if the cited artifacts already exist.
Read the existing handoff sources and logs.
Write only the missing or malformed handoff file in the required schema.
If the audit log already contains an entry for this task, update that entry instead of appending a duplicate.
```
