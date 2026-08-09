# Qwen profile

Use this only as an adjustment to `local-model-workflow`. These are observed tendencies, not guarantees for every Qwen release or quantization.

## Useful defaults

- Prefer binary criteria: **pass -> advance; fail -> fix one cause**.
- Keep only 5–8 active tasks.
- State explicitly that completing one task does not end the turn.
- Require real `plan_tracker` updates.
- Replace a completed tracker when a new user request or correction begins.
- Do not refactor code that already satisfies its requirement and test.
- Prefer focused tests during work and full regression at checkpoints.
- Check context preventively rather than waiting for overflow.

## Common failure patterns

### Overthinking

Qwen may reconsider an already-working library, API, or architecture. Redirect to the smallest evidence-producing action.

### Status without execution

Require:

```text
complete -> tracker update -> next in_progress -> execute immediately
```

### Tracker drift

Narration and tracker state may disagree. Treat the actual tracker as authoritative and update it.

### Test-result overgeneralization

Qwen may report a requirement as covered because related tests pass.

For critical behavior require:

```text
exact input -> exact execution path -> exact expected output
```

Do not extrapolate PASS from nearby tests or total pass count.

### False completion

A backend suite does not prove GUI behavior. User screenshots, logs, or reproducible manual failures override earlier completion claims and should become regression tests.

### Context accumulation

Large plans, repeated reads, and long logs consume context quickly. Use small batches and preventive compaction.
