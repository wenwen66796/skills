---
name: split-agent-workflow
description: "Use when the user wants to set up or migrate a repo-local workflow where one agent handles planning and review while another agent implements code. Useful for Claude-review/Codex-implement patterns, worker-reviewer handoffs, audit logs, orchestration loops, bounded code changes, acceptance checks, and reusable repo-local agent contracts. Triggers: 'split agent workflow', 'worker reviewer', 'claude review codex code', 'multi-agent coding workflow', 'handoff loop', 'repo-local review flow', 'plan review implement'."
---

# Iron Law

Do not leave the collaboration model implicit. Make roles, handoffs, validation, and stop conditions explicit in files that live inside the target repository.

## Purpose

Use this skill to migrate a stable two-agent collaboration pattern into another codebase:

- planner/reviewer agent: defines scope, reviews outputs, decides acceptance
- worker agent: reads code, implements changes, runs checks, writes primary handoff
- orchestrator: calls agents, validates handoffs, retries repairs, records progress

This skill is for repo-local reuse. The output should be a small set of files that any later run can rely on without re-explaining the process.

## Workflow

Skill Progress:

- [ ] Step 1: Understand the target repo
  - [ ] Identify the project type and main execution flow
  - [ ] Identify what counts as a "task", "artifact", and "acceptance" in this repo
- [ ] Step 2: Choose the control-plane files
  - [ ] Add a repo-local role contract
  - [ ] Add a reviewer contract
  - [ ] Add workflow/audit notes
  - [ ] Add handoff JSON schemas
- [ ] Step 3: Add the orchestrator
  - [ ] Define worker prompt
  - [ ] Define reviewer prompt
  - [ ] Add handoff validation
  - [ ] Add fallback/repair path
- [ ] Step 4: Bind outputs to the repo
  - [ ] Update paths, task IDs, and artifact names for the target project
  - [ ] Remove domain-specific terms from the source project
- [ ] Step 5: Validate the migration
  - [ ] Check required files exist
  - [ ] Check prompts match the schemas
  - [ ] Check the orchestrator can reject malformed handoffs
  - [ ] Check the reviewer can write a terminal verdict
- [ ] Step 6: Summarize usage
  - [ ] Tell the user what to copy into other repos
  - [ ] State what fields must be customized
  - [ ] State what should stay fixed

## Required Outputs

For a migrated split-agent workflow, create or update these repo-local files:

- `AGENTS.md` or equivalent role contract
- reviewer-only contract file, for example `CLAUDE.md`
- `handoff/worker_to_reviewer.json`
- `handoff/reviewer_to_worker.json`
- `docs/workflow_status.md` or equivalent state log
- `docs/audit_report.md` or equivalent reviewer log
- `scripts/loop.py` or equivalent orchestrator

## Execution Rules

- Keep the workflow repo-local. Do not rely on memory-only conventions.
- Separate responsibilities strictly:
  - reviewer/planner does not own the implementation
  - worker does not own final acceptance
  - orchestrator does not invent domain conclusions
- Reuse existing expensive artifacts when they already exist and are valid.
- If values are reported from source files, copy exact values from those files.
- Prefer small deterministic validation logic over trusting narrative claims.
- If a handoff is missing or malformed, repair that handoff before updating secondary notes.

## Confirmation Gates

Stop and confirm with the user before:

- introducing a destructive workflow
- overwriting an established repo contract
- adding project-wide process rules that differ from the existing team model
- forcing expensive reruns when valid artifacts already exist

## When To Load References

- Load `references/migration.md` when mapping this workflow into a new repo.
- Load `references/prompts.md` when you need ready-to-use worker/reviewer/user prompts.
- Load `references/templates.md` when you need file templates for contracts, handoffs, and status logs.
- Load `references/orchestrator.md` when you need the control-plane behavior for `loop.py`.

## Anti-Patterns

Do not:

- describe the workflow only in chat without writing repo files
- let both agents edit the same ownership boundary by default
- let the worker decide "approved" or "merged"
- accept handoff metrics or test results without artifact-backed checks
- append duplicate audit entries for the same task when an update should replace them
- port over source-project domain nouns that do not belong in the target repo

## Pre-Delivery Checklist

- [ ] The repo now contains explicit role contracts
- [ ] The worker and reviewer outputs have JSON schemas
- [ ] The orchestrator can detect malformed or stale handoffs
- [ ] The reviewer writes verdict JSON before secondary audit notes
- [ ] The migrated files use target-repo terminology, not source-project terminology
- [ ] The user has a clear list of what to customize in future repos
