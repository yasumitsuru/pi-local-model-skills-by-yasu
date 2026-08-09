---
name: pyside6-testing
description: Use when implementing or validating a PySide6 GUI where widgets, state transitions, signals, lifecycle events, keyboard input, or user interactions may fail despite passing imports or backend tests.
---

# PySide6 Testing

## Four validation layers

A GUI is complete only when applicable layers pass:

1. **logic** — backend/domain behavior;
2. **structure** — widgets and layouts are attached and visible;
3. **interaction** — real clicks and keys execute behavior;
4. **state/lifecycle** — transitions and startup/shutdown effects are correct.

`QApplication` staying open proves startup only.

## Structural checks

For `QMainWindow` verify:

- a central widget exists when required;
- layouts belong to widgets, not directly to `QMainWindow`;
- `setCentralWidget(...)` is used;
- expected widgets are in layouts;
- QSS does not hide controls.

## Real interaction

Prefer `QTest` or equivalent real widget interaction over direct handler calls.

Test critical end-to-end flows through buttons or keys and assert visible state.

## State-dependent behavior

When controls behave differently by state, explicitly test transitions such as:

```text
INITIAL -> EDITING -> RESULT
INITIAL -> EDITING -> ERROR
RESULT -> new input
ERROR -> clear/backspace
```

Typical states are `INITIAL`, `EDITING`, `RESULT`, and `ERROR`.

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

Startup and shutdown side effects should normally occur once per session.

Check duplicate paths such as:

- `closeEvent`;
- `QApplication.aboutToQuit`;
- `finally`;
- destructors;
- duplicate signal connections.

If logging lifecycle events, verify exactly one START and one CLOSE per session.

## Manual evidence becomes automation

If a user finds a GUI failure manually:

1. reproduce it with the same interaction;
2. add a GUI regression test for that exact flow;
3. fix it;
4. retain the test.

Do not generalize PASS from a similar flow.

## Completion report

Prefer exact cases:

```text
25.5 - 0.5 -> 25            PASS
ERROR + Backspace -> 0      PASS
10 % 100 -> 10              PASS
START count/session -> 1    PASS
CLOSE count/session -> 1    PASS
```

Then report the full suite and compile/import checks.

If visual or interactive behavior was not tested, state that explicitly.
