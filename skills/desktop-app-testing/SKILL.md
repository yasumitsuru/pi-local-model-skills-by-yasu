---
name: desktop-app-testing
description: Use when validating desktop applications, GUI runtimes, packaged executables, visual error dialogs, child-process lifecycle, target-OS behavior, or cleanup between repeated application tests.
---

# Desktop App Testing

## Overview

Desktop validation requires observing the application on the environment and artifact that actually matter.

Build success is not runtime success.

## Environment gate

Before desktop tests determine:

```text
target OS
actual OS/runtime
GUI available?
development or packaged artifact?
```

For Windows-targeted runtime, useful checks include:

```powershell
$PSVersionTable
[System.Environment]::OSVersion
node -p "process.platform"
```

If target is Windows and actual environment is WSL/Linux/headless,
do not report Windows desktop runtime as PASS.

## Runtime layers

```text
DESKTOP_RUNTIME
= development desktop app running

PACKAGED_RUNTIME
= final packaged application running

TARGET_OS
= intended operating system
```

Development runtime PASS does not prove packaged runtime.

## Visual error = FAIL

A process existing is not enough.

```text
Electron starts
+
"JavaScript error occurred in the main process"
=
startup FAIL
```

Record the error, close the dialog safely, clean up the attempt, then debug.

## Test-attempt hygiene

Each attempt:

```text
launch
-> observe
-> interact
-> record evidence
-> close
-> verify cleanup
-> next attempt
```

Do not accumulate application windows, error dialogs, backend servers, or child processes.

## Process cleanup safety

Prefer PIDs/process handles created by the current test.

PowerShell pattern:

```powershell
$p = Start-Process ... -PassThru
# test
Stop-Process -Id $p.Id
```

When child processes exist, identify the process tree belonging to that attempt.

Avoid indiscriminate global kills such as:

```text
taskkill /F /IM python.exe
taskkill /F /IM node.exe
taskkill /F /IM electron.exe
```

when unrelated processes may exist.

## Lifecycle validation

Source code containing cleanup handlers proves implementation, not runtime behavior.

Validate:

```text
launch app
-> child starts
-> close app normally
-> child exits
-> no orphan remains
```

## Representative interaction

A desktop smoke test should exercise at least one meaningful user flow,
not only window creation.

## Final artifact rule

After the final rebuild, test the **newest exact artifact**.

Do not reuse smoke-test evidence from an older binary.

## Logs as evidence

Runtime logs can support claims for events they actually record, such as:
application start, specific operation, and application close.

Logs do not prove visual correctness by themselves.

## Environment failure vs application failure

Classify runtime failure as:

```text
APPLICATION
ENVIRONMENT
UNKNOWN
```

Do not rewrite production code merely to make the wrong environment behave like the target OS.

When the environment blocks testing, report target validation `UNVERIFIED`.

## Completion report

Prefer explicit fields:

```text
actual environment:
target environment:
development startup:
GUI visible:
representative interaction:
visual error dialogs:
child cleanup:
packaged artifact startup:
packaged GUI:
target-OS validation:
orphan processes:
```

Use only evidence from the corresponding layer.
