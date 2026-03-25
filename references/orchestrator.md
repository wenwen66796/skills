# Orchestrator Notes

Use this when creating or adapting `scripts/loop.py`.

## Minimum Behaviors

The orchestrator should:

1. reset stale handoff files before a task run
2. invoke the worker first
3. validate the worker handoff structure and cited values
4. ask the worker for one repair pass if the handoff is malformed
5. invoke the reviewer
6. verify reviewer verdict JSON exists and is valid
7. repair a missing reviewer handoff from existing audit artifacts if needed
8. stop only on a terminal verdict

## Important Guardrails

- stale handoffs must not seed the next task silently
- handoff validation should compare against authoritative source artifacts
- reviewer repair should write verdict JSON first, not only notes
- duplicate audit entries for the same task should be updated, not appended

## Recommended Terminal Verdicts

- `APPROVE`
- `REQUEST_CHANGES`
- `INCONCLUSIVE`

## Recommended Validation Dimensions

- required files exist
- scope stayed bounded
- reported results match source artifacts
- documentation stays consistent
- best known baseline was not incorrectly overwritten
