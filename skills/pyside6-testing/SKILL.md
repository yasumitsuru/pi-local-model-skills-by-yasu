---
name: pyside6-testing
description: Use when implementing or validating a PySide6 GUI where widgets, layouts, signals, keyboard input, or user interactions may fail even though imports or non-GUI tests pass.
---

# PySide6 Testing

## Three independent validation layers

A PySide6 application is complete only when all applicable layers pass:

1. **logic** — domain/backend behavior;
2. **GUI structure** — widgets and layouts exist and are visible;
3. **GUI interaction** — clicks/keys actually change state and execute actions.

`QApplication` starting without an exception proves only startup.

## Structural checks

For `QMainWindow`, verify the UI is attached correctly:

- a central widget exists when the design requires one;
- layouts belong to widgets, not directly to `QMainWindow`;
- `setCentralWidget(...)` is called;
- expected widgets are added to layouts;
- QSS does not accidentally hide controls.

Do not accept widget counts alone as proof that controls render.

## Signal/slot checks

Test actual signals. A common PySide6 pitfall is `QPushButton.clicked(bool)`.

Unsafe capture:

```python
button.clicked.connect(lambda value=text: handler(value))
```

The emitted `checked` boolean may replace `value`.

Use a signature that explicitly consumes the signal argument, for example:

```python
button.clicked.connect(
    lambda checked=False, value=text: handler(value)
)
```

Audit similar lambdas only when they receive Qt signal arguments; do not refactor unrelated handlers.

## Automated interaction

Prefer real widget interaction over directly calling handler methods. Use Qt/PySide6 testing facilities available in the project, such as `QTest`, to click buttons and send keys.

At minimum test critical flows, for example:

```text
button click -> visible display/state change
multi-button sequence -> expected state
action button -> expected result
clear/backspace -> expected state
keyboard shortcut -> expected action
```

Tests should run without human interaction when practical.

## Manual/functional smoke test

After automated tests, launch the application and verify the primary user flow. For a calculator-like GUI, this means controls are visible and a representative calculation works through actual controls.

Do not report:

```text
GUI: OK
```

merely because the process stayed open.

## Completion

Before declaring success:

- backend tests pass;
- GUI interaction tests pass;
- syntax/import checks pass;
- no traceback appears during representative interaction;
- the actual user-facing flow works.

Report which layers were tested. If visual behavior was not verified, state that explicitly.
