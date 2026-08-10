---
name: local-model-workflow
description: Use when a local coding model is executing multi-step implementation or correction work and shows looping, stale task state, repeated work, over-planning, unreliable continuation, environment mismatch, evidence inflation, or excessive context growth.
---

# Local Model Workflow

## Core state machine

```text
current task -> implement -> validate
  pass -> complete -> next
  fail -> fix one proven cause -> validate again
```

Completing one task does not end the turn.

## Active plan window

Keep only **5–8 concrete tasks** active.

When a batch finishes:

1. update the real tracker;
2. check whether the **global objective** is finished;
3. if unfinished, check context;
4. compact at about 70%+ when `compact_context` is available;
5. replace the completed batch with the next 5–8 tasks;
6. mark exactly one `in_progress`;
7. continue immediately.

**Batch complete != global objective complete.**

## New request reset

When a genuinely new request or correction phase begins:

- replace a previously completed tracker;
- create a fresh 5–8 task plan;
- mark exactly one task `in_progress`;
- start execution immediately.

Do not reset because of context compaction or automatic continuation.

## Environment gate

Before platform-dependent validation determine:

```text
required environment
actual environment
compatible?
```

Examples of environment-sensitive work:

- Windows `.exe` runtime;
- Electron desktop runtime;
- GUI visibility;
- installer execution;
- process lifecycle/cleanup;
- `%LOCALAPPDATA%`;
- Windows-specific PyInstaller/electron-builder output.

Useful checks include:

```powershell
$PSVersionTable
[System.Environment]::OSVersion
node -p "process.platform"
```

If Windows runtime is required but the actual environment is Linux/WSL/headless,
do not use it as substitute evidence. Mark the Windows runtime requirement
`UNVERIFIED`.

## Execution-surface classification

Classify important evidence by the layer actually exercised:

```text
SOURCE
UNIT
API
FRONTEND
INTEGRATION
DESKTOP_RUNTIME
PACKAGED_RUNTIME
TARGET_OS
```

A PASS at one layer does not automatically promote higher layers.

```text
API PASS on Linux
!=
PACKAGED_RUNTIME PASS on Windows
```

## Environment failure vs application failure

When a test fails classify it as:

```text
APPLICATION
ENVIRONMENT
UNKNOWN
```

Do not modify production code merely to accommodate a limitation of the wrong
test environment.

If the environment blocks the required test:

- preserve production behavior;
- record the limitation;
- mark target validation `UNVERIFIED`;
- state the exact next validation step for the correct environment.

## User evidence overrides prior completion

If a screenshot, log, reproducible failure, or manual test contradicts a prior PASS:

1. treat the failure as real until disproven;
2. reproduce the exact behavior;
3. add/select a regression test for the exact input;
4. make the smallest proven correction;
5. rerun focused and full regression checks.

## Evidence boundaries

Report only what the performed check proves.

```text
source inspection        != runtime PASS
tests pass               != packaged artifact PASS
build exit 0             != executable startup PASS
artifact exists          != GUI visible PASS
code unchanged           != runtime behavior verified
wrong OS runtime         != target OS validation
```

If a requirement was not observed, report `UNVERIFIED`.

### Final-artifact rule

Runtime evidence belongs to the exact artifact that was tested.

If packaging, metadata, resources, bundling, preload, or build configuration
creates a new artifact, rerun the required smoke/runtime checks on that artifact.

## Test environment hygiene

For tests opening applications, dialogs, servers, or child processes:

```text
launch
-> observe
-> record evidence
-> cleanup that attempt
-> next attempt
```

Do not accumulate windows, error dialogs, Electron instances, backend servers,
or orphan processes.

Prefer PIDs/process handles created by the current attempt.

Do not indiscriminately kill every `python.exe`, `node.exe`, or `electron.exe`
when unrelated processes may exist.

## Persistent session recovery

For long or multi-session projects maintain a short checkpoint such as:

```text
PROJECT_STATE.md
```

Recommended fields:

```text
OBJECTIVE
ARCHITECTURE
VALIDATED
UNVERIFIED
CURRENT_FAILURE
IMPORTANT_FILES
LAST_TESTS
NEXT_ACTION
```

Keep it factual and compact. Do not store long reasoning or discarded hypotheses.

After a lost session:

```text
PROJECT_STATE.md
-> filesystem/configuration
-> reproduce critical evidence when needed
-> fresh tracker
-> continue
```

Do not restart a project merely because conversational context was lost.

## Anti-loop

Loop signals include:

- rereading without new evidence;
- reconsidering working architecture;
- rewriting passing code without failing evidence;
- repeated planning instead of execution;
- repeated completion messages;
- repeating a known cause without testing it.

When detected:

```text
hypothesis -> smallest evidence-producing action -> result -> next action
```

## Context control

Use `context_info` after roughly 5 tasks, large output, or prolonged debugging.

At about 70%+ use `compact_context`, preserving:

- global objective;
- tracker;
- changed files;
- settled decisions;
- actual environment;
- latest evidence and its layer;
- unresolved errors.

Continue after compaction.

## Completion evidence

Final reports should distinguish:

```text
OBSERVED    direct evidence exists
INFERRED    plausible but not verified
UNVERIFIED  not checked or wrong environment
```

Do not convert `INFERRED` or `UNVERIFIED` into `PASS`.

## Related skills

- `desktop-app-testing` for desktop GUI/process/runtime validation.
- `python-testing` for Python behavior and regressions.
- `pyside6-testing` for Qt-specific testing.

## Model profiles

For Qwen-family models, consult [profiles/qwen.md](profiles/qwen.md).
