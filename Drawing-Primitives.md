# Drawing Primitives

`Window` exposes a set of immediate-mode drawing methods that wrap SDL3 renderer calls. All methods are no-ops if the window has not been successfully created (`getCreated() == false`).

---

## Color format

All color parameters are `uint32_t` values in **0xRRGGBB** format (24-bit RGB, no alpha in most methods). The library splits the value into its RGB components internally before passing them to `SDL_SetRenderDrawColor`.

```cpp
uint32_t red   = 0xFF0000;
uint32_t green = 0x00FF00;
uint32_t blue  = 0x0000FF;
uint32_t white = 0xFFFFFF;
uint32_t black = 0x000000;
```

---

## Frame management

### `fill(uint32_t color)`
Fills the entire renderer surface with a solid color. Internally calls `SDL_SetRenderDrawColor` then `SDL_RenderClear`.

### `clear()`
Shorthand for `fill(0x000000)` — fills the frame with black.

### `render()`
Presents the back buffer to the screen (`SDL_RenderPresent`). Must be called once per frame after all drawing is done.

---

## Color state

### `setColor(uint32_t color)`
Sets the active draw color for subsequent raw SDL operations. The three high-level pixel/line/rect methods each set the color themselves, so you rarely need to call this directly.

---

## Pixel drawing

### `fastPutPixel(unsigned int x, unsigned int y)`
Draws a pixel at `(x, y)` using the **current** draw color set by `setColor`. No bounds checking — fast path.

### `fastPutPixel(unsigned int x, unsigned int y, uint32_t color)`
Same as above but sets the color first. Still no bounds checking.

### `putPixel(unsigned int x, unsigned int y)`
Bounds-checked version. Clamps `x` and `y` to the range `[1, screenSize-1]`. Uses the current draw color.

### `putPixel(unsigned int x, unsigned int y, uint32_t color)`
Bounds-checked version that also sets the draw color first.

> **Tip:** Prefer `fastPutPixel` in tight loops where you know coordinates are valid. Use `putPixel` for user-driven or unchecked coordinates.

---

## Line drawing

### `drawLine(int x1, int y1, int x2, int y2, uint32_t color)`
Draws a straight line from `(x1, y1)` to `(x2, y2)` in the given color. Wraps `SDL_RenderLine`.

```cpp
win.drawLine(0, 0, 100, 100, 0xFF0000);   // red diagonal
```

---

## Rectangle drawing

### `drawRect(int x, int y, int size_x, int size_y, uint32_t color)`
Draws a **filled** rectangle with its top-left corner at `(x, y)` and the given dimensions. Wraps `SDL_RenderFillRect` with an `SDL_FRect`.

```cpp
win.drawRect(50, 50, 200, 100, 0x00FF00);   // green filled rectangle
```

All widget draw routines use `drawRect` to paint their backgrounds and borders.

---

## Coordinate clamping

### `clip(int& x, int& y)`
Modifies `x` and `y` in-place to keep them inside the window bounds `[1, screenSize-1]`. Useful before drawing user-controlled coordinates.

---

## Text drawing

Text rendering is powered by **SDL3_ttf** using the Arial 48 pt font loaded at window creation.

### `drawChar(char c, uint16_t x, uint16_t y, uint32_t color)`
Draws a single character at `(x, y)`. Internally delegates to `drawString`.

### `drawString(std::string text, uint16_t x, uint16_t y, uint32_t color)`
Renders a UTF-8 string using `TTF_RenderText_Blended`, converts the resulting surface to a texture with `SDL_CreateTextureFromSurface`, and renders it with `SDL_RenderTexture`. The texture and surface are destroyed immediately after rendering.

```cpp
win.drawString("Score: 100", 10, 10, 0xFFFFFF);
```

> **Note:** Because a new texture is created on every call, `drawString` is not suitable for high-frequency rendering of large amounts of text. Consider caching textures for performance-critical text.

---

## Reading pixels

### `getPixel(uint16_t x, uint16_t y)` → `uint32_t`
Reads back the pixel color at `(x, y)` from the renderer using `SDL_RenderReadPixels`. This is a **GPU readback** and is very slow; use only for debugging or infrequent checks.

---

## Widget rendering

### `drawWidgets()`
Iterates `Window::widgets` and calls each visible widget's `draw` function pointer:

```cpp
for (auto& b : widgets) {
    if (b->visible) {
        pos = getWidgetAbsolutPosition(*b);
        b->draw(this, b, pos[0], pos[1]);
    }
}
```

The absolute position is computed via the [[Anchor System]] before each draw call. Call this method once per frame, after `fill`/`clear` but before `render`.
