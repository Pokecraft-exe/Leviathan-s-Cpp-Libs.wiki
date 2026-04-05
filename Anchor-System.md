# Anchor System

The anchor system allows widgets to be pinned to different corners of the window so they reposition correctly when the window is resized.

---

## How it works

Every `BaseWidget` stores an `ANCHOR` value (default `NORTH_WEST`). When `Window::drawWidgets()` or `pollEvent()` need the widget's real screen position, they call:

```cpp
std::array<int, 2> Window::getWidgetAbsolutPosition(BaseWidget& b);
```

This method starts from the widget's logical `(x, y)` and applies an offset based on the difference between the **current** window size and the **base** (original) window size.

---

## Anchor values and their offset calculations

```cpp
case ANCHOR::NORTH_WEST:
    // No adjustment — (x, y) are absolute.
    break;

case ANCHOR::NORTH_EAST:
    x += (SCREEN_WIDTH - SCREEN_BASE_WIDTH);
    break;

case ANCHOR::SOUTH_WEST:
    y -= (SCREEN_BASE_HEIGHT - SCREEN_HEIGHT);
    break;

case ANCHOR::SOUTH_EAST:
    x -= (SCREEN_BASE_WIDTH - SCREEN_WIDTH);
    y -= (SCREEN_BASE_HEIGHT - SCREEN_HEIGHT);
    break;
```

### `NORTH_WEST` (default)
The widget does not move when the window is resized. `(x, y)` is the fixed pixel position from the top-left corner.

### `NORTH_EAST`
The widget is pinned to the **right** side. When the window grows wider by `Δw` pixels, the widget's X position shifts right by `Δw`, keeping it a fixed distance from the right edge.

```
absolute_x = x + (currentWidth - baseWidth)
```

### `SOUTH_WEST`
The widget is pinned to the **bottom-left**. When the window grows taller by `Δh` pixels, the widget's Y position shifts down by `Δh`.

```
absolute_y = y + (currentHeight - baseHeight)
// rewritten from the subtraction: -(baseH - currentH) = currentH - baseH
```

### `SOUTH_EAST`
The widget is pinned to the **bottom-right**. Both X and Y shift to follow the window's bottom-right corner.

```
absolute_x = x + (currentWidth  - baseWidth)
absolute_y = y + (currentHeight - baseHeight)
```

---

## Base size vs. current size

| Field | Description |
|---|---|
| `SCREEN_BASE_WIDTH` / `SCREEN_BASE_HEIGHT` | Set once at window creation (or when `setSize(..., reset=true)` is called). Represents the "design" resolution. |
| `SCREEN_WIDTH` / `SCREEN_HEIGHT` | Updated every time the window is resized via `pollEvent` → `setSize`. |

As long as the window stays at its original size, all offsets are zero and every anchor behaves like `NORTH_WEST`.

---

## Usage example

```cpp
Window win("Demo", 800, 600);   // base size = 800×600
win.setResizable();

// Pinned to top-left — stays at (10, 10) regardless of resize
Label topLeft("Top-left", 0, 10, 10);
topLeft.attach(win);

// Pinned to top-right — stays 10px from the right edge
Label topRight("Top-right", 0, win.getBaseSizeX() - 100, 10);
topRight.anchor = ANCHOR::NORTH_EAST;
topRight.attach(win);

// Pinned to bottom-left — stays 10px from the bottom edge
Button quit("Quit", 10, win.getBaseSizeY() - 40, 80, 30, 0xFF0000, quitCb, nullptr);
quit.anchor = ANCHOR::SOUTH_WEST;
quit.attach(win);
```

---

## Resizability prerequisite

Anchors other than `NORTH_WEST` are only useful when the window can be resized. Call `win.setResizable()` to enable resizable mode. Note that `setResizable()` destroys and recreates the SDL window internally.
