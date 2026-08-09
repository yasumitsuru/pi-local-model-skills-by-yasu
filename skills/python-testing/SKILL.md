---
name: python-testing
description: Use when implementing, fixing, or verifying Python behavior and exact regression coverage, syntax, imports, runtime results, test evidence, or validation-layer boundaries must be established before completion.
---

# Python Testing

## Test exact behavior

For a feature or bug:

1. identify the exact observable behavior;
2. add/select the smallest relevant test;
3. confirm failure when practical;
4. make the minimum production change;
5. rerun the focused test;
6. run full regression at checkpoints/final.

A nearby passing test does not prove the requested behavior.

## Manual failure becomes regression

When a user reproduces a bug that escaped the suite:

```text
exact user input -> failing regression test -> fix -> focused pass -> full pass
```

Keep the regression unless later proven invalid.

## Behavioral coverage

For every critical PASS, identify and execute a test using the same input and execution path.

Bad:

```text
percentage: OK
```

Better:

```text
10 % 100 -> 10       PASS
200 + 10% -> 220     PASS
```

Do not infer coverage from test counts.

## Validation-layer boundaries

State what each check proves.

```text
pytest engine tests       -> tested Python behavior
compileall exit 0         -> Python syntax/compilation
import check              -> importability
PyInstaller build exit 0  -> packaging command succeeded
```

Python tests do **not** automatically prove that a packaged executable starts, renders a GUI, finds runtime resources, or writes logs in its deployed environment.

After generating a new final artifact, runtime evidence from an older artifact cannot be reused for the new one.

## Never hide failures

Do not:

- change expected values merely to make tests green;
- delete a failure without proving it invalid;
- swallow exceptions to silence errors;
- claim success from inspection alone.

## Useful checks

```powershell
python -m pytest path/to/test_file.py -q
python -m pytest -q
python -m py_compile file.py
python -m compileall -q .
python -c "import package_or_module"
```

Use the project's configured environment.

## Interpret results literally

- exit `0` means that command succeeded;
- non-zero requires investigation;
- silent `py_compile` can be success;
- malformed validation commands must be fixed and rerun;
- never invent pass counts.

## Final evidence

Report:

- exact critical inputs/outputs;
- full suite result;
- syntax/import result;
- validation layer actually exercised;
- anything not executed as `UNVERIFIED`.

Passing backend tests prove only backend behavior.
