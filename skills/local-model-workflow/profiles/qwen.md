# Qwen profile

Use this only as an adjustment to `local-model-workflow`. These are observed tendencies, not guarantees for every Qwen release or quantization.

## Useful defaults

- Prefer **pass -> advance; fail -> fix one cause**.
- Keep only 5–8 active tasks.
- Completing one task does not end the turn.
- Require real `plan_tracker` updates.
- Replace a completed tracker when a new request/correction begins.
- Do not refactor passing code without evidence.
- Prefer focused tests during work and full regression at checkpoints.
- Check context before overflow.

## Common failure patterns

### Overthinking

Qwen may reconsider an already-working library, API, or architecture. Redirect to the smallest evidence-producing action.

### Status without execution

Require:

```text
complete -> tracker update -> next in_progress -> execute immediately
```

### Tracker drift

Narration and tracker state may disagree. Treat the actual tracker as authoritative.

### Test-result overgeneralization

Qwen may report a requirement as covered because related tests pass.

Require:

```text
exact input -> exact execution path -> exact expected output
```

Do not extrapolate PASS from nearby tests or total pass count.

### Evidence inflation

Qwen may turn a plausible inference into a reported PASS.

Typical invalid promotions:

```text
build exit 0 -> "EXE startup PASS"
file exists -> "runtime works"
code unchanged -> "logging still active PASS"
old smoke test -> "new rebuilt binary PASS"
```

Require direct evidence at the claimed layer. Otherwise report `UNVERIFIED`.

### False completion

Backend tests do not prove GUI behavior. User screenshots, logs, or reproducible manual failures override earlier completion claims and should become regression tests.

### Context accumulation

Large plans, repeated reads, and long logs consume context quickly. Use small batches and preventive compaction.
