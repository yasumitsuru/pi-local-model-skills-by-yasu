---
name: pyside6-testing
description: Use when implementing or validating a PySide6 GUI where widgets, state transitions, signals, lifecycle events, packaged executables, keyboard input, or user interactions may fail despite passing imports, builds, or backend tests.
---

# PySide6 Testing

## Validation layers

Validate applicable layers separately:

1. logic;
2. structure;
3. interaction;
4. state/lifecycle;
5. packaged runtime.

`QApplication` staying open proves startup only.

## Structural checks

For `QMainWindow` verify central widget, layouts, `setCentralWidget(...)`, expected widgets, and visibility.

## Real interaction

Prefer `QTest` or equivalent real widget interaction over direct handler calls.

## State-dependent behavior

Explicitly test transitions such as:

```text
INITIAL -> EDITING -> RESULT
INITIAL -> EDITING -> ERROR
RESULT -> new input
ERROR -> clear/backspace
```

## Qt signal pitfall

`QPushButton.clicked` emits `checked: bool`.

Safer pattern:

```python
button.clicked.connect(
    lambda checked=False, value=text: handler(value)
)
```

## Lifecycle integrity

Check duplicate shutdown/startup paths and verify one START and one CLOSE per session when logging.

## Packaged artifact

```text
build succeeded != GUI runtime verified
EXE exists       != EXE started
source unchanged != packaged runtime verified
```

After the last rebuild, smoke-test the exact final executable.

## Related desktop validation

Use `desktop-app-testing` for target-OS checks, visual error dialogs,
packaged-runtime validation, child-process cleanup, and repeated GUI test hygiene.
