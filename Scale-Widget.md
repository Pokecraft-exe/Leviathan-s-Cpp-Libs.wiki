# Scale Widget

`SimplerDirectMediaLayer::Scale` is a draggable slider that maps a cursor position to a floating-point value in the range `[0, max]`. It can be oriented horizontally or vertically.

---

## Header

```cpp
#include "SDL/Widgets.hpp"
```

---

## Class definition

```cpp
class Scale : public BaseWidget {
public:
    Scale() {};
    Scale(int x, int y, int sizex, int sizey,
          int max,
          bool horizontal = true,
          DRAG_CALL* onDrag = nullptr);
    bool   horizontal = true;
    void*  ptr        = nullptr;
    float  value      = 0;
    int    max        = 100;
};
```

---

## Constructor

```cpp
Scale(int x, int y,
      int sizex, int sizey,
      int max,
      bool horizontal = true,
      DRAG_CALL* onDrag = nullptr);
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `x`, `y` | `int` | — | Position (relative to anchor) |
| `sizex`, `sizey` | `int` | — | Total slider track dimensions in pixels |
| `max` | `int` | — | Maximum value (minimum is always 0) |
| `horizontal` | `bool` | `true` | `true` = horizontal track, `false` = vertical |
| `onDrag` | `DRAG_CALL*` | `nullptr` | User callback invoked after each drag update |

The constructor wires three function pointers:
- `draw = DrawScale` — the rendering function.
- `drag = DragScale` — the internal value-update handler.
- `onClick = clickScale` — sets value on direct click.

It sets `Type = WIDGET_TYPE::DRAGGABLE | WIDGET_TYPE::FOCUSABLE | WIDGET_TYPE::CLICKABLE`.

If `onDrag` is `nullptr`, it is replaced with `defaultOnDrag` (a no-op), so calling code can always safely invoke `onDrag`.

---

## Fields

| Field | Type | Description |
|---|---|---|
| `horizontal` | `bool` | Slider orientation |
| `value` | `float` | Current value in `[0.0, max]` |
| `max` | `int` | Maximum value |
| `ptr` | `void*` | Reserved for user data; not used internally |

---

## Value calculation

### Horizontal slider

```
value = (mouseX - x) * max / sizex
```

Clamped to `[0, max]`.

### Vertical slider

```
value = (mouseY - y) * max / sizey
```

Clamped to `[0, max]`.

The knob is positioned proportionally along the track:

```
knobOffset = value * (trackSize - KNOB_SIZE) / max
```

where `KNOB_SIZE = 20` pixels.

---

## Rendering

```cpp
constexpr int PADDING   = 2;
constexpr int KNOB_SIZE = 20;
```

**Horizontal layout:**
1. Grey border 2 px beyond the track.
2. White track background.
3. Grey shadow behind the knob (`0xAAAAAA`).
4. Dark grey knob (`0x666666`), 20 px wide, positioned at `knobOffset` along the track.

**Vertical layout:**
Same structure but knob is 20 px tall and positioned along the Y axis.

---

## Interaction: click

`clickScale` is called on a left-click inside the bounding box:

```cpp
int clickScale(void* _this) {
    float mousex, mousey;
    SDL_GetMouseState(&mousex, &mousey);
    ((Scale*)_this)->drag(_this, mousex, mousey);
    return 0;
}
```

This immediately snaps the value to the clicked position, in addition to enabling drag via focus.

---

## Interaction: drag

While the Scale is focused and the left mouse button is held (`DRAGGABLE` path in `pollEvent`):

1. `drag(this, mouseX, mouseY)` — `DragScale` updates `value`.
2. `onDrag(this, mouseX, mouseY)` — your user callback is called.

---

## `onDrag` callback

```cpp
typedef int DRAG_CALL(void* widget, int mouseX, int mouseY);
```

Receives a pointer to the `Scale` widget itself (not a separate `ptr`). Cast and read `value` inside the callback:

```cpp
int volumeChanged(void* widget, int mx, int my) {
    Scale* s = (Scale*)widget;
    setVolume(s->value / s->max);   // normalise to [0, 1]
    return 0;
}

Scale volume(50, 50, 200, 20, 100, true, volumeChanged);
volume.attach(win);
```

---

## `defaultOnDrag`

A public free function that does nothing:

```cpp
void defaultOnDrag(void*, int, int) { return; }
```

Automatically assigned when `onDrag = nullptr` is passed to the constructor.

---

## Interaction flags

| Flag | Set? |
|---|---|
| `CLICKABLE` | ✓ |
| `KBTYPABLE` | ✗ |
| `FOCUSABLE` | ✓ |
| `DRAGGABLE` | ✓ |

---

## Usage example

```cpp
// Horizontal slider, range 0–255, with callback
int brightness = 128;

int onBrightnessChange(void* widget, int, int) {
    brightness = (int)((Scale*)widget)->value;
    return 0;
}

Scale brightSlider(100, 200, 300, 20, 255, true, onBrightnessChange);
brightSlider.value = 128.0f;   // set initial position
brightSlider.attach(win);
```

---

## Limitations

- `value` is `float` but `max` is `int`. The step resolution is `max / sizex` per pixel, which can lose precision for large `max` values on small tracks.
- The knob size is hardcoded to 20 px; it cannot be configured.
- Keyboard control (arrow keys) is not implemented.
