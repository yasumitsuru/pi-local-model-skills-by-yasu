# Qwen profile

Use this only as an adjustment to `local-model-workflow`. These are observed tendencies, not guarantees for every Qwen release or quantization.

## Useful defaults

- Prefer **pass -> advance; fail -> fix one cause**.
- Keep only 5–8 active tasks.
- Completing one batch does not complete the global objective.
- Require real tracker updates.
- Do not refactor passing code without evidence.
- Verify the actual environment before platform-specific work.
- Check context before overflow.

## Common failure patterns

### Overthinking

Qwen may reconsider already-working architecture. Redirect to the smallest evidence-producing action.

### Recognized-cause loop

Qwen may identify a plausible cause but keep restating it instead of testing it.

Require:

```text
hypothesis -> exact test -> result -> minimal change -> retest
```

Do not allow repeated “I need to...” analysis without new evidence.

### Test-result overgeneralization

Require:

```text
exact input -> exact execution path -> exact expected output
```

Do not extrapolate PASS from nearby tests or total pass count.

### Evidence inflation

Invalid promotions include:

```text
build exit 0 -> "EXE startup PASS"
file exists -> "runtime works"
code unchanged -> "runtime still PASS"
old smoke test -> "new rebuilt binary PASS"
WSL execution -> "Windows runtime PASS"
```

Require direct evidence at the claimed layer. Otherwise report `UNVERIFIED`.

### Environment workaround drift

Qwen may modify production code to work around limitations of WSL, headless
sessions, containers, or missing GUI support even when the product target is
another environment.

Before editing classify:

```text
application bug
environment limitation
unknown
```

If the target environment is unavailable, preserve the intended architecture
and mark target runtime validation `UNVERIFIED`.

### False completion

Backend tests do not prove GUI behavior.
A completed batch does not prove the global goal is finished.

### Context accumulation

Use small batches, persistent checkpoints for long projects, and preventive compaction.
