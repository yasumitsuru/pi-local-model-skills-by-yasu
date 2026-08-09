---
name: python-testing
description: Use when implementing, fixing, or verifying Python code and test results, imports, syntax, runtime behavior, or regression safety must be established before completion.
---

# Python Testing

## Test the behavior that matters

For a feature or bug fix:

1. identify one observable behavior;
2. add or select the smallest relevant test;
3. confirm the test exposes the missing/broken behavior when practical;
4. make the minimum production change;
5. rerun the focused test;
6. advance only when it passes.

Prefer focused tests during development. Run the full suite at checkpoints and before completion.

## Never hide failures

Do not:

- change expected values merely to make a test green;
- delete a failing test without proving it is invalid;
- catch broad exceptions only to silence a failure;
- claim success from code inspection alone.

A failure is evidence. Find the cause.

## Useful verification commands

Choose commands appropriate to the repository:

```powershell
python -m pytest path/to/test_file.py -q
python -m pytest -q
python -m py_compile file.py
python -m compileall -q .
```

For imports, use a minimal non-interactive check when needed:

```powershell
python -c "import package_or_module"
```

Use the project's configured Python executable or environment rather than silently switching interpreters.

## Read exit codes correctly

- exit code `0` is evidence that the command succeeded;
- non-zero requires investigation;
- no terminal output from `py_compile` can be normal success;
- do not invent pass counts or execution results.

If a validation command itself is malformed, fix the command and rerun it; do not treat the command error as a source-code failure.

## Regression

Before completion:

1. run the complete relevant test suite;
2. run syntax/compile validation where useful;
3. exercise the main runtime path if tests do not cover it;
4. report the exact real result.

If tests cover only the engine/backend, say so. Passing tests prove only the behavior they actually exercise.
