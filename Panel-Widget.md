# Panel Widget

`SimplerDirectMediaLayer::Panel` is a container widget that hosts a virtual sub-window, allowing widgets to be grouped and rendered within a bounded region. It is the most complex widget in the library and is still under active development.

---

## Header

```cpp
#include "SDL/Widgets.hpp"
```

---

## Class definition

```cpp
class Panel : public BaseWidget {
private:
    Window* base           = nullptr;
    Scale*  scrollX        = nullptr;
    Scale*  scrollY        = nullptr;
    int     contentSizeX   = 0;
    int     contentSizeY   = 0;
    int     scrollOffsetX  = 0;
    int     scrollOffsetY  = 0;
public:
    enum class Flags { ... };
    enum class ScrollBarDirection { ... };

    Panel() {};
    Panel(int x, int y, int sizeX, int sizeY, int flags);

    Window* getWidgetAttachable();
    void Detach();
    void Reattach();
};
```

---

## Constructor

```cpp
Panel(int x, int y, int sizeX, int sizeY, int flags);
```

| Parameter | Type | Description |
|---|---|---|
| `x`, `y` | `int` | Position of the panel (relative to anchor) |
| `sizeX`, `sizeY` | `int` | Visible dimensions of the panel in pixels |
| `flags` | `int` | Bitmask of `Panel::Flags` values |

Internally, the constructor allocates a raw `Window` object via `malloc` (not `new`) and sets its `SCREEN_*` fields to match the panel size. This virtual window acts as an attachment point for child widgets.

---

## Flags enum

```cpp
enum class Flags {
    None         = 0b0000,
    DynamicSizeX = 0b0001,   // Panel can grow horizontally
    DynamicSizeY = 0b0010,   // Panel can grow vertically
    ScrollableX  = 0b0100,   // Horizontal scrollbar (reserved)
    ScrollableY  = 0b1000,   // Vertical scrollbar (reserved)
};
```

> ⚠️ `ScrollableX` and `ScrollableY` are declared but the `addScrollBar` method is currently commented out. Scrolling is not yet functional.

---

## `ScrollBarDirection` enum

```cpp
enum class ScrollBarDirection {
    None       = 0,
    Horizontal = 0b01,
    Vertical   = 0b10,
};
```

Reserved for future scrollbar integration.

---

## Adding child widgets

`getWidgetAttachable()` returns the internal virtual `Window&`. Pass it to any widget's `attach()` call to make that widget a child of the Panel:

```cpp
Panel panel(50, 50, 400, 300, 0);
panel.attach(win);   // attach Panel itself to the main window

Label lbl("Inside panel", 0x000000, 10, 10);
lbl.attach(panel.getWidgetAttachable());   // lbl is now a child of the panel
```

---

## `Detach()` and `Reattach()`

These methods manage the lifecycle of the internal virtual window:

### `Detach()`
```cpp
void Panel::Detach();
```
1. Copies the current widget list from `base`.
2. `free(base)` — frees the raw-allocated virtual window.
3. Allocates a fresh `Window` via `new Window()` (which triggers SDL init again).

### `Reattach()`
```cpp
void Panel::Reattach();
```
Calls `delete base` — destroys the internal virtual window (triggers its destructor and SDL cleanup).

> ⚠️ **Implementation note:** `Detach()` and `Reattach()` are asymmetric and appear to be under construction. `Detach` allocates a new window but does not restore the copied widget list. `Reattach` only destroys without creating a replacement. Use with caution.

---

## Relationship with `Window`

`Panel` is declared as a `friend` of `Window`, which allows its constructor to directly access the private `SCREEN_*` fields of the virtual window:

```cpp
base->SCREEN_BASE_HEIGHT = sizeY;
base->SCREEN_BASE_WIDTH  = sizeX;
base->SCREEN_HEIGHT      = sizeY;
base->SCREEN_WIDTH       = sizeX;
```

This tight coupling is why the Panel can create a properly sized virtual window without going through the normal `Window` constructor flow.

---

## Current state and limitations

| Feature | Status |
|---|---|
| Widget containment via virtual `Window` | ✓ Functional |
| `Flags::DynamicSizeX/Y` | Declared, not implemented |
| `Flags::ScrollableX/Y` | Declared, `addScrollBar` commented out |
| `scrollOffsetX/Y` fields | Declared, not applied to rendering |
| `Detach` / `Reattach` symmetry | Incomplete |
| Clipping child widgets to panel bounds | Not implemented |

The Panel is best suited at this stage as a **logical grouping** mechanism rather than a fully featured scrollable container. Clipping, scrolling, and clean detach/reattach cycles are planned features.

---

## Usage example

```cpp
Panel settings(20, 20, 500, 400, 0);
settings.attach(win);

Label title("Settings", 0x000000, 10, 10);
title.attach(settings.getWidgetAttachable());

CheckBox audio("Audio", 10, 40);
audio.attach(settings.getWidgetAttachable());
```
