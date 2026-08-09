---
name: pyside6-testing
description: Use when implementing or validating a PySide6 GUI where widgets, state transitions, signals, lifecycle events, packaged executables, keyboard input, or user interactions may fail despite passing imports, builds, or backend tests.
---

# PySide6 Testing

## Validation layers

A GUI is complete only when applicable layers pass:

1. **logic** — backend/domain behavior;
2. **structure** — widgets/layouts are attached and visible;
3. **interaction** — real clicks/keys execute behavior;
4. **state/lifecycle** — transitions and startup/shutdown effects are correct;
5. **packaged runtime** — the final frozen/release artifact actually starts and behaves correctly.

`QApplication` staying open proves startup only.

## Structural checks

For `QMainWindow` verify:

- central widget exists when required;
- layouts belong to widgets, not directly to `QMainWindow`;
- `setCentralWidget(...)` is used;
- expected widgets are in layouts;
- QSS does not hide controls.

## Real interaction

Prefer `QTest` or equivalent real widget interaction over direct handler calls.
Test critical flows through buttons/keys and assert visible state.

## State-dependent behavior

Explicitly test transitions such as:

```text
INITIAL -> EDITING -> RESULT
INITIAL -> EDITING -> ERROR
RESULT -> new input
ERROR -> clear/backspace
```

Test both behavior and displayed text.

## Qt signal pitfall

`QPushButton.clicked` emits `checked: bool`.

Unsafe:

```python
button.clicked.connect(lambda value=text: handler(value))
```

Safer:

```python
button.clicked.connect(
    lambda checked=False, value=text: handler(value)
)
```

Audit only handlers affected by emitted signal arguments.

## Lifecycle integrity

Startup/shutdown side effects should normally occur once per session.

Check duplicate paths such as:

- `closeEvent`;
- `QApplication.aboutToQuit`;
- `finally`;
- destructors;
- duplicate signal connections.

If logging lifecycle events, verify one START and one CLOSE per session.

## Packaged/frozen artifact

For PyInstaller or another packager:

```text
build succeeded != GUI runtime verified
EXE exists       != EXE started
console=False    != observed absence of console
source unchanged != packaged runtime verified
```

After the **last rebuild**, smoke-test the exact final executable.

When applicable validate:

- process starts;
- GUI becomes visible;
- representative controls work;
- no unexpected console appears;
- runtime resources resolve;
- logging/runtime side effects occur;
- normal close produces expected lifecycle event.

If a final rebuild changes metadata, bundling, resources, spec, or packaging configuration, rerun the smoke test even when application source files were untouched.

## Logs as runtime evidence

A session log can provide strong evidence that the packaged application:

- started;
- received the tested inputs;
- executed a calculation;
- closed normally.

Use it as evidence only for events it actually records. A log cannot by itself prove visual layout quality unless that was separately observed.

## Manual evidence becomes automation

If a user finds a GUI failure manually:

1. reproduce the same interaction;
2. add a GUI regression test;
3. fix it;
4. retain the test.

Do not generalize PASS from a similar flow.

## Completion report

Prefer exact observed cases:

```text
25.5 - 0.5 -> 25            PASS
ERROR + Backspace -> 0      PASS
10 % 100 -> 10              PASS
START count/session -> 1    PASS
CLOSE count/session -> 1    PASS
```

For packaged artifacts, explicitly report:

```text
final artifact startup      PASS/FAIL/UNVERIFIED
GUI visible                 PASS/FAIL/UNVERIFIED
runtime log created         PASS/FAIL/UNVERIFIED
```

Never promote build success or static inspection to runtime PASS.
