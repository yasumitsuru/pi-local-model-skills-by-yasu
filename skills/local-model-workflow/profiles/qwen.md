# Qwen profile

Use this profile only as an adjustment to `local-model-workflow`. These are observed tendencies, not guarantees for every Qwen release or quantization.

## Useful defaults

- Prefer concrete, binary completion criteria: **pass -> advance; fail -> fix one cause**.
- Keep the active plan small: usually 5–8 microtasks.
- State explicitly that completing one microtask does not end the turn.
- Require real `plan_tracker` updates; Qwen may narrate completion without changing tracker state.
- After a plan reaches 100%, create a new correction plan for newly discovered work.
- Tell the model not to refactor code that already satisfies a requirement and passes its test.
- Avoid making it investigate settled basics unless a real error points there.
- Use root-cause debugging only after a reproducible failure exists.
- Prefer focused tests during implementation and full regression at checkpoints.
- Check context preventively; do not wait for overflow.

## Common failure patterns observed

### Overthinking

Qwen may question an already-correct library, API, or architectural choice. Redirect to the smallest evidence-producing action.

### Status without execution

It may write “next task” and end the turn. Require:

```text
complete -> tracker update -> next in_progress -> execute immediately
```

### Tracker drift

Prose and the visual task tracker may disagree. Treat the actual tracker as authoritative and update it explicitly.

### False completion from weak validation

A passing backend test suite does not prove a GUI works. Require validation at the layer the user actually interacts with.

### Context accumulation

Long tool logs, repeated file reads, and large up-front plans can consume the window quickly. Use small batches plus preventive compaction.
