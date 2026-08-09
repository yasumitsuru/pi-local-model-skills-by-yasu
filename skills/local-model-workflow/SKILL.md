---
name: local-model-workflow
description: Use when a local coding model is executing a multi-step implementation task and shows looping, repeated work, over-planning, stalled continuation, tracker drift, or excessive context growth.
---

# Local Model Workflow

## Core rule

Work as a small state machine:

```text
current microtask -> implement -> validate
  pass -> mark complete -> next
  fail -> fix one proven cause -> validate again
```

Finishing a microtask does **not** mean ending the turn.

## Plan in batches

Keep only **5–8 concrete microtasks** in the active plan.

When a batch finishes:

1. do not wait for the user;
2. check context usage when `context_info` is available;
3. use `compact_context` at about **70%+** usage;
4. create the next batch automatically;
5. update the tracker;
6. continue with the first new task.

Stop only when the overall goal is complete, an external blocker exists, or a genuinely non-inferable user decision is required.

## Tracker discipline

If `plan_tracker` exists:

- exactly one task is `in_progress`;
- mark a task `complete` only after validation;
- then mark the next task `in_progress`;
- a prose status message does not replace a tracker update;
- never repeat a completed task without evidence of regression.

If new work appears after a plan is already 100% complete, create a **new short correction plan**. Never keep working while the visible tracker still represents an old completed plan.

## Anti-loop

Loop signals include:

- rereading the same file without new evidence;
- reconsidering a working architecture;
- alternating between equivalent implementations;
- rewriting passing code without a failing test;
- repeated planning without tool execution;
- repeating completion messages;
- investigating already-known basics instead of acting.

When detected, stop analysis, choose the smallest concrete next action, execute it, validate it, and continue.

If two solutions satisfy the requirement, choose the simpler one. **Working + verified = advance.**

## Failures

For a specific failure:

1. reproduce it;
2. make one targeted correction;
3. validate.

After repeated failed attempts, switch to root-cause debugging before editing again. Do not make multiple speculative changes at once.

## Context control

When available, use `context_info` after roughly 5 microtasks, after large terminal output, or after prolonged debugging.

At about 70%+ context use `compact_context`. Preserve:

- overall objective;
- tracker state;
- completed/current/next tasks;
- files changed;
- decisions that should not be reconsidered;
- latest test results;
- unresolved errors.

After compaction, continue from the current task. Do not restart the project.

## Completion evidence

Do not conclude from narration or assumptions. Require real checks appropriate to the project: tests, build/syntax validation, and functional smoke tests.

Do not perform a final “cleanup refactor” after everything passes.

## Model profiles

Profiles are optional refinements, not replacements for this workflow. If the active model belongs to the Qwen family and Qwen-specific behavior is relevant, consult the [Qwen profile](profiles/qwen.md).
