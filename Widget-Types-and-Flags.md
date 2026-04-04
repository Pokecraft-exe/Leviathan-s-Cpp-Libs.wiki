# Widget Types and Flags

## `WIDGET_TYPE` bitmask

Every widget has an integer field `BaseWidget::Type` that is a bitmask of one or more `WIDGET_TYPE` values. The `pollEvent` method tests these flags to decide which interaction path to activate.

```cpp
enum WIDGET_TYPE {
    NULL_TYPE  = 0b00000000,   // 0  — no interaction
    CLICKABLE  = 0b00000001,   // 1  — calls onClick on left click
    KBTYPABLE  = 0b00000010,   // 2  — add keyboard input when focused
    FOCUSABLE  = 0b00000100,   // 4  — can receive focus on left click
    DRAGGABLE  = 0b00001000,   // 8  — receives drag callbacks while focused + mouse down
};
```

### Flag descriptions

#### `NULL_TYPE` (0)
The widget participates in rendering only. `pollEvent` ignores it completely. Used by `Label` and `Image`.

#### `CLICKABLE` (1)
When the user left-clicks inside the widget's bounding box, `onClick(onClickPtr)` is called. The `Button`, `CheckBox`, and `Scale` widgets uses this flag.

> A `CLICKABLE` hit breaks the widget iteration loop — no further widgets in the list are checked.

#### `KBTYPABLE` (2)
When this widget is focused and a `KEYDOWN` event fires:
- Backspace (scancode 42) removes the last character from `keyboardValue`.
- Any other key appends `SDL_GetKeyName(key)` to `keyboardValue`.

Used exclusively by `Entry`.

#### `FOCUSABLE` (4)
A left click inside the widget's bounding box sets `Window::focused = widget`. The focused widget can then receive `KBTYPABLE` and `DRAGGABLE` events. Used by `Entry` and `Scale`.

#### `DRAGGABLE` (8)
While this widget is focused and the left mouse button is held, `MOUSEMOTION` events call `drag(widget, mouseX, mouseY)` (the internal handler) followed by `onDrag(widget, mouseX, mouseY)` (the user callback). Used by `Scale`.

---

### Combining flags

Flags are OR-combined. Example from `Scale`:

```cpp
Type = WIDGET_TYPE::DRAGGABLE | WIDGET_TYPE::FOCUSABLE | WIDGET_TYPE::CLICKABLE;
```

This means the Scale widget:
- Is clicked to set an initial value (`CLICKABLE`).
- Receives focus on click (`FOCUSABLE`).
- Tracks drag movement while focused (`DRAGGABLE`).

---

## `ANCHOR` enum

The anchor determines how a widget's `(x, y)` coordinates are interpreted relative to the window — especially when the window is resized.

```cpp
enum ANCHOR {
    NORTH_WEST = 0,   // top-left (default)
    NORTH_EAST,       // top-right
    SOUTH_WEST,       // bottom-left
    SOUTH_EAST,       // bottom-right
};
```

See [[Anchor System]] for the full explanation of how each anchor adjusts the widget's absolute position.

---

## Widget flag reference table

| Widget | `CLICKABLE` | `KBTYPABLE` | `FOCUSABLE` | `DRAGGABLE` |
|---|:---:|:---:|:---:|:---:|
| `Label` | ✗ | ✗ | ✗ | ✗ |
| `Image` | ✗ | ✗ | ✗ | ✗ |
| `Button` | ✓ | ✗ | ✗ | ✗ |
| `CheckBox` | ✓ | ✗ | ✗ | ✗ |
| `Entry` | ✗ | ✓ | ✓ | ✗ |
| `Scale` | ✓ | ✗ | ✓ | ✓ |
| `Panel` | — | — | — | — |
