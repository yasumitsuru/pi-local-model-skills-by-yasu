---
name: local-model-workflow
description: Use when a local coding model is executing multi-step implementation or correction work and shows looping, stale task state, repeated work, over-planning, unreliable continuation, evidence inflation, or excessive context growth.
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
2. if the global objective is unfinished, check context;
3. compact at about 70%+ when `compact_context` is available;
4. create the next 5–8 tasks;
5. mark exactly one `in_progress`;
6. continue immediately.

Do not wait for the user between batches.

## New request reset

When a genuinely new user request or correction phase begins:

- if the previous tracker is 100% complete, clear or replace it;
- create a fresh 5–8 task plan;
- mark exactly one task `in_progress`;
- start execution immediately.

Do not reset because of context compaction or automatic continuation.
Never work under a stale completed tracker such as `6/6` or `45/45`.

## Tracker discipline

If `plan_tracker` exists:

- exactly one task is `in_progress`;
- mark `complete` only after validation;
- prose status does not replace tracker state;
- do not repeat completed work without regression evidence.

New work after completion requires a new correction plan.

## User evidence overrides prior completion

If a screenshot, log, reproducible failure, or manual test contradicts a previous PASS:

1. treat the failure as real until disproven;
2. reproduce the exact behavior;
3. add/select a regression test for that exact input;
4. make the smallest proven correction;
5. rerun focused and full regression checks.

Never dismiss current user evidence using an older passing report.

## Evidence boundaries

Report only what the performed check actually proves.

```text
source inspection        != runtime PASS
tests pass               != packaged artifact PASS
build exit 0             != executable startup PASS
artifact exists          != GUI visible PASS
code unchanged           != runtime behavior verified
```

Use `PASS` only for behavior directly observed by an appropriate check.

If a requirement was not executed or observed, report `UNVERIFIED`, not an inferred PASS.

### Final-artifact rule

Runtime evidence belongs to the exact artifact that was tested.

If packaging, metadata, bundling, resources, or build configuration produce a **new final artifact**, rerun the required smoke/runtime checks on that artifact. Do not reuse runtime evidence from the previous binary.

## Anti-loop

Loop signals include:

- rereading without new evidence;
- reconsidering working architecture;
- alternating equivalent implementations;
- rewriting passing code without a failing test;
- planning repeatedly instead of executing;
- repeated completion messages;
- investigating settled basics without an error pointing there.

When detected, stop analysis, choose the smallest evidence-producing action, execute it, validate it, and continue.

**Working + verified = advance.**

## Failure escalation

First failure: targeted fix.  
Second similar failure: reevaluate the assumption.  
Repeated failure: root-cause debugging before more edits.

Do not stack speculative changes.

## Context control

Use `context_info` after roughly 5 tasks, large output, or prolonged debugging.

At about 70%+ use `compact_context`, preserving:

- objective;
- tracker state;
- completed/current/next work;
- changed files;
- settled decisions;
- latest evidence and its layer;
- unresolved errors.

Continue from the current task after compaction.

## Completion evidence

Require evidence appropriate to the changed layer: focused tests, full regression, syntax/build validation, and user-facing runtime checks when applicable.

A total test count alone does not prove a critical behavior was exercised.

Final reports should distinguish:

```text
OBSERVED   direct evidence exists
INFERRED   plausible but not verified
UNVERIFIED not checked
```

Do not convert `INFERRED` or `UNVERIFIED` into `PASS`.

Do not perform a final cleanup refactor after everything passes.

## Model profiles

For Qwen-family models, consult the [Qwen profile](profiles/qwen.md).
