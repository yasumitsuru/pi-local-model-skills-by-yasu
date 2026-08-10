---
name: python-testing
description: Use when implementing, fixing, or verifying Python behavior and exact regression coverage, syntax, imports, runtime results, test evidence, environment-specific validation, or validation-layer boundaries must be established before completion.
---

# Python Testing

## Exact behavior first

For important behavior:

```text
exact input
-> expected output
-> focused test
-> minimal fix
-> focused pass
-> full regression
```

A nearby passing test does not prove the requested behavior.

## Manual failure becomes regression

When the user reproduces a bug that escaped the suite:

```text
exact user input -> failing regression -> fix -> focused pass -> full pass
```

## Validation-layer boundaries

```text
pytest                  -> tested Python behavior
compileall exit 0       -> Python syntax/compilation
import check            -> importability
PyInstaller build exit 0 -> packaging command succeeded
```

Python tests do not automatically prove packaged executable startup or GUI behavior.

## Platform-specific evidence

Record the environment for platform-dependent results.

```text
pytest on WSL/Linux
-> Python behavior in that environment

Windows EXE executed on Windows
-> packaged runtime on Windows

WSL cannot validate Windows GUI
-> Windows GUI remains UNVERIFIED
```

Do not use Linux/WSL runtime evidence as proof of Windows-specific packaged behavior.

If the wrong environment causes failure, do not change production code solely to
make that invalid environment pass.

## Interpret results literally

- exit `0` means that command succeeded;
- non-zero requires investigation;
- never invent pass counts;
- after a new final artifact, old runtime evidence does not validate the new one.

## Final evidence

Report:

- exact critical inputs/outputs;
- suite result;
- actual execution environment;
- validation layer exercised;
- anything not executed as `UNVERIFIED`.
