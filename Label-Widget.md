# Label Widget

`SimplerDirectMediaLayer::Label` renders a static text string at a fixed position. It has no interactive flags and does not respond to mouse or keyboard input.

---

## Header

```cpp
#include "SDL/Widgets.hpp"
```

---

## Class definition

```cpp
class Label : public BaseWidget {
public:
    Label() {}
    Label(std::string text, uint32_t color, int x, int y);
    std::string text  = "";
    uint32_t    color = 0;
};
```

---

## Constructor

```cpp
Label(std::string text, uint32_t color, int x, int y);
```

| Parameter | Type | Description |
|---|---|---|
| `text` | `std::string` | The string to display |
| `color` | `uint32_t` | Text color in `0xRRGGBB` format |
| `x` | `int` | X position (relative to anchor) |
| `y` | `int` | Y position (relative to anchor) |

The constructor also automatically computes the widget's bounding box:

```cpp
sizex = 11 * text.size();   // approximate width based on character count
sizey = 11;                  // approximate single-line height
```

> **Note:** The size estimate (`11 px per character`) is a rough approximation. The actual rendered width depends on the font (Arial 48 pt). These dimensions are used for layout only; they do not affect the visual rendering.

---

## Fields

| Field | Type | Description |
|---|---|---|
| `text` | `std::string` | The display string (can be modified after construction) |
| `color` | `uint32_t` | Text color in `0xRRGGBB` |

---

## Rendering

The internal draw function `drawLabel` calls `Window::drawString`:

```cpp
void drawLabel(void* w, void* _this, int x, int y) {
    ((Window*)w)->drawString(((Label*)_this)->text, x, y, ((Label*)_this)->color);
}
```

`Window::drawString` uses `TTF_RenderText_Blended` for smooth anti-aliased text output.

---

## Usage

```cpp
Label score("Score: 0", 0xFFFFFF, 10, 10);
score.attach(win);

// Update text dynamically:
score.text = "Score: 42";
```

---

## Interaction flags

| Flag | Set? |
|---|---|
| `CLICKABLE` | ✗ |
| `KBTYPABLE` | ✗ |
| `FOCUSABLE` | ✗ |
| `DRAGGABLE` | ✗ |

`Label` has `Type = NULL_TYPE`. It is completely passive.

---

## Limitations

- The size estimate for the bounding box (`11 × charCount`) is not accurate for proportional fonts. If you need precise hit-testing or layout, measure the text yourself and set `sizex` / `sizey` manually after construction.
- Text is rendered fresh each frame via a temporary SDL texture. For high-frequency updates, this is fine; for static labels with very long strings, consider caching.
