# Entry Widget

`SimplerDirectMediaLayer::Entry` is a single-line text input field. It becomes active when clicked and accumulates keyboard input in its `keyboardValue` string.

---

## Header

```cpp
#include "SDL/Widgets.hpp"
```

---

## Class definition

```cpp
class Entry : public BaseWidget {
public:
    Entry() {}
    Entry(std::string placeHolder, int x, int y, int sizex, int sizey);
    std::string placeHolder = "";
};
```

---

## Constructor

```cpp
Entry(std::string placeHolder, int x, int y, int sizex, int sizey);
```

| Parameter | Type | Description |
|---|---|---|
| `placeHolder` | `std::string` | Hint text shown when the field is empty |
| `x`, `y` | `int` | Position (relative to anchor) |
| `sizex`, `sizey` | `int` | Field width and height in pixels |

The constructor also:
- Initialises `keyboardValue = ""`.
- Sets `Type = WIDGET_TYPE::FOCUSABLE | WIDGET_TYPE::KBTYPABLE`.

---

## Fields

| Field | Source | Description |
|---|---|---|
| `placeHolder` | `Entry` | Hint text (shown in grey when `keyboardValue` is empty) |
| `keyboardValue` | `BaseWidget` | The actual typed content; accumulates on `KEYDOWN` events |

---

## Rendering

```cpp
void drawEntry(void* w, void* _this, int x, int y) {
    // 1. Grey border/shadow
    win->drawRect(x-2, y-2, sizex+2, sizey+2, 0xAAAAAA);
    // 2. White background
    win->drawRect(x, y, sizex, sizey, 0xFFFFFF);
    // 3. Text content or placeholder
    if (keyboardValue == "")
        win->drawString(placeHolder, x, y, 0x555555);   // grey placeholder
    else
        win->drawString(keyboardValue, x, y, 0x000000); // black typed text
}
```

---

## Keyboard input behaviour

When the Entry widget is focused and a `KEYDOWN` event fires (see [[Event System]]):

- **Backspace** (scancode 42): Removes the last character from `keyboardValue` (if non-empty).
- **Any other key**: Appends `SDL_GetKeyName(e.key.key)` to `keyboardValue`.

> `SDL_GetKeyName` returns human-readable names like `"A"`, `"Space"`, `"Return"`, `"Left Shift"`, etc. These are appended verbatim as strings, not as characters, so the raw value of `keyboardValue` may contain multi-character tokens for special keys. Post-process as needed.

---

## Focus behaviour

Focus is set by clicking inside the widget's bounding box. Because `Entry` has the `FOCUSABLE` flag, `pollEvent` sets `Window::focused = this` on a left-click hit. The cursor is not drawn; there is no visual focus indicator in the current implementation.

---

## Interaction flags

| Flag | Set? |
|---|---|
| `CLICKABLE` | ✗ |
| `KBTYPABLE` | ✓ |
| `FOCUSABLE` | ✓ |
| `DRAGGABLE` | ✗ |

---

## Usage example

```cpp
Entry nameField("Enter your name...", 100, 100, 200, 30);
nameField.attach(win);

// After the game loop:
std::string playerName = nameField.keyboardValue;
```

---

## Limitations

- **Key names, not characters**: `SDL_GetKeyName` returns display names. For single printable characters this is usually fine (`"A"` → `"A"`), but modifier keys (`"Left Shift"`, `"Left Ctrl"`) are appended literally. You may want to filter `keyboardValue` or handle `KEYDOWN` events manually for production use.
- **No cursor rendering**: There is no blinking caret or selection highlight.
- **No clipboard support**: Paste is not implemented.
- **Single-line only**: Multi-line input is not supported.
