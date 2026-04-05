# CheckBox Widget

`SimplerDirectMediaLayer::CheckBox` is a boolean toggle control. It extends `Button` with a `checked` state and renders a small box with an optional `X` mark.

---

## Header

```cpp
#include "SDL/Widgets.hpp"
```

---

## Class definition

```cpp
class CheckBox : public Button {
public:
    CheckBox() {}
    CheckBox(std::string text, int x, int y);
    bool checked = false;
};
```

`CheckBox` inherits from `Button`, which itself inherits from `BaseWidget`. It does not add any new public methods — only the extra `checked` field and overridden draw/click behaviour.

---

## Constructor

```cpp
CheckBox(std::string text, int x, int y);
```

| Parameter | Type | Description |
|---|---|---|
| `text` | `std::string` | Label displayed to the right of the checkbox box |
| `x`, `y` | `int` | Position (relative to anchor) |

The constructor hardcodes the box size:

```cpp
sizex = 10;   // box width
sizey = 10;   // box height
color = 0;    // unused by the draw function; box is always white
```

It also sets:
- `onClick = (FUNCTION_CALL*)CheckBoxOnClick` — the internal toggle callback.
- `onClickPtr = this` — passes the `CheckBox` itself so the callback can flip `checked`.
- `Type = WIDGET_TYPE::CLICKABLE`.

Width and height (`sizex`, `sizey`) refer to the **checkbox box only**, not including the label to the right.

---

## Fields

| Field | Type | Description |
|---|---|---|
| `checked` | `bool` | Current toggle state (`false` = unchecked, `true` = checked) |
| `text` | `std::string` (from `Button`) | Label text shown beside the box |

---

## Rendering

```cpp
void drawCheckBox(void* w, void* _this, int x, int y) {
    constexpr int PADDING   = 2;
    constexpr int SHADOW_SIZE = 1;
    constexpr int X_OFFSET  = 15;   // pixels between box and label

    // 1. Grey border
    win->drawRect(x-PADDING, y-PADDING, sizex+PADDING, sizey+PADDING, 0xAAAAAA);
    // 2. White box background
    win->drawRect(x, y, sizex, sizey, 0xFFFFFF);
    // 3. Checkmark — 'X' character if checked
    if (checked)
        win->drawChar('X', x + SHADOW_SIZE, y + SHADOW_SIZE, 0x000000);
    // 4. Label text 15px to the right of the box
    win->drawString(text, x + X_OFFSET, y, 0x000000);
}
```

The checkmark is a plain `'X'` character rendered in black inside the white box. The label always appears 15 px to the right of the box.

---

## Click behaviour

The internal `CheckBoxOnClick` callback simply flips `checked`:

```cpp
void CheckBoxOnClick(void* _this) {
    ((CheckBox*)_this)->checked = !((CheckBox*)_this)->checked;
}
```

This callback is wired to `onClick` and `onClickPtr = this` in the constructor. You cannot replace it with a custom callback without subclassing, but you can read `checked` every frame.

---

## Interaction flags

| Flag | Set? |
|---|---|
| `CLICKABLE` | ✓ |
| `KBTYPABLE` | ✗ |
| `FOCUSABLE` | ✗ |
| `DRAGGABLE` | ✗ |

---

## Usage example

```cpp
CheckBox soundEnabled("Enable sound", 100, 100);
soundEnabled.attach(win);

// Later, in the game loop or on submit:
if (soundEnabled.checked) {
    enableAudio();
}
```

---

## Limitations

- **Fixed box size**: The box is always 10×10 px. There is no constructor parameter to change it.
- **No custom click callback**: The click callback is hardcoded to toggle `checked`. Reacting to the toggle requires polling `checked` each frame or subclassing.
- **X character as checkmark**: The checkmark is rendered via `drawChar('X', ...)`, which uses the TTF font (Arial 48 pt scaled), so it may appear oversized relative to the 10×10 box depending on DPI.
