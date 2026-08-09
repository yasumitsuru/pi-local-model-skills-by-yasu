---
name: python-testing
description: Use when implementing, fixing, or verifying Python behavior and exact regression coverage, syntax, imports, runtime results, or test evidence must be established before completion.
---

# Python Testing

## Test exact behavior

For a feature or bug:

1. identify the exact observable behavior;
2. add or select the smallest relevant test;
3. confirm the failure when practical;
4. make the minimum production change;
5. rerun the focused test;
6. run full regression at checkpoints and final verification.

A nearby passing test does not prove the requested behavior.

## Manual failure becomes regression

When a user reproduces a bug that escaped the suite:

```text
exact user input -> failing regression test -> fix -> focused pass -> full pass
```

Keep the regression test unless it is later proven invalid.

## Behavioral coverage

For every critical result reported as PASS, identify and execute a test that exercises the **same input and execution path**.

Bad:

```text
percentage: OK
```

Better:

```text
10 % 100 -> 10          PASS
200 + 10% -> 220        PASS
```

Do not infer coverage from test counts.

## Never hide failures

Do not:

- change expected values merely to make tests green;
- delete a failing test without proving it invalid;
- swallow exceptions to silence errors;
- claim success from code inspection alone.

## Useful checks

```powershell
python -m pytest path/to/test_file.py -q
python -m pytest -q
python -m py_compile file.py
python -m compileall -q .
python -c "import package_or_module"
```

Use the project's configured interpreter or environment.

## Interpret results literally

- exit `0` means the command succeeded;
- non-zero requires investigation;
- silent `py_compile` can mean success;
- malformed validation commands must be fixed and rerun;
- never invent pass counts.

## Final evidence

Report:

- exact critical inputs and outputs;
- full suite result;
- syntax/import result;
- any layer not actually tested.

Passing backend tests prove only backend behavior.
