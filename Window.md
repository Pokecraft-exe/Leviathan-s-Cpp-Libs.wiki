# Window

`SimplerDirectMediaLayer::Window` is the central class of the library. It owns the SDL window handle, the SDL renderer, the TTF font, and the list of attached widgets.

---

## Header

```cpp
#include "SDL/Window.hpp"
```

---

## Constructors

```cpp
Window();
Window(const char* name);
Window(const char* name, unsigned int w, unsigned int h);
```

| Parameter | Description |
|---|---|
| `name` | Title bar text. Defaults to `"window"` |
| `w`, `h` | Initial width and height in pixels. Defaults to `640 × 480` |

All three constructors call `SDL_Init(SDL_INIT_VIDEO)` and `TTF_Init()` if they have not been called yet, then create the SDL window, the SDL renderer, and load `arial.ttf` at 48 pt. Failure at any of these steps raises a typed exception (see [[Getting Started]]).

A static `LinkedList<Window*>` named `CREATED_WINDOWS` tracks every live instance so the library knows when to call `SDL_Quit`.

---

## Getters

| Method | Return type | Description |
|---|---|---|
| `getSizeX()` | `int` | Current window width (changes on resize) |
| `getSizeY()` | `int` | Current window height |
| `getBaseSizeX()` | `int` | Original/base width (set at creation) |
| `getBaseSizeY()` | `int` | Original/base height |
| `getCreated()` | `bool` | `true` after a successful `createWindow` call |
| `getResizable()` | `bool` | `true` if the window is in resizable mode |
| `getPixel(x, y)` | `uint32_t` | Reads back the ARGB value of a single pixel via `SDL_RenderReadPixels` |
| `getSDLWindow()` | `SDL_Window**` | Raw SDL window pointer (for advanced SDL usage) |
| `getSDLRenderer()` | `SDL_Renderer*` | Raw SDL renderer pointer |
| `getEvent()` | `SDL_Event&` | Reference to the last polled event |
| `getWidgetAbsolutPosition(b)` | `std::array<int,2>` | Resolves a widget's on-screen position after applying its [[Anchor System\|anchor]] offset |

---

## Setters / window management

### `setResizable()`
Toggles resizability by destroying and recreating the SDL window with `SDL_WINDOW_RESIZABLE`. The current width/height are preserved.

### `setIcon(std::string path)`
Loads a BMP file from `path` with `SDL_LoadBMP` and sets it as the window icon via `SDL_SetWindowIcon`.

### `setSize(unsigned int w, unsigned int h, bool reset = false)`
Changes the window dimensions. If `reset` is `true`, the *base* size is also updated (used by the [[Anchor System]] to calculate widget offsets). Always calls `SDL_SyncWindow` after resizing.

### `setName(std::string name)`
Updates the title bar text with `SDL_SetWindowTitle`.

### `setMousePos(int x, int y)`
Warps the mouse cursor inside the window to `(x, y)` via `SDL_WarpMouseInWindow`.

### `setFullScreen()` / `setWindowed()`
Switches between fullscreen and windowed modes by calling `SDL_SetWindowFullscreen(window, 1/0)`.

---

## Static cursor helpers

```cpp
static bool showCursor();   // SDL_ShowCursor()
static bool hideCursor();   // SDL_HideCursor()
```

These are thin wrappers around the corresponding SDL3 functions and can be called without a `Window` instance.

---

## Public members

```cpp
BaseWidget*                    focused  = nullptr;
Iterables::LinkedList<BaseWidget*> widgets = {};
```

- `focused` — the widget that currently has input focus (set automatically by `pollEvent()`).
- `widgets` — the ordered list of widgets attached to this window. Widgets insert themselves via `BaseWidget::attach(Window&)` and remove themselves in their destructor.

---

## Lifecycle

```cpp
void destroy();   // Destroys the SDL window and renderer; safe to call manually
~Window();        // Calls destroy(); if last window, calls SDL_Quit / TTF_Quit
```

After `destroy()` is called, `getCreated()` returns `false` and all drawing/event methods become no-ops.

---

## Exception types

All are nested public classes derived from `std::exception`.

```cpp
class WindowNotCreatedException;    // SDL_CreateWindow failed
class RendererNotCreatedException;  // SDL_CreateRenderer failed
class FontNotLoadedException;       // TTF_OpenFont failed
class WindowException;              // General runtime error (e.g., TTF text render failed)
```

`WindowException` takes a `const char*` message and prints it to stdout immediately on construction.
