# Getting Started

This page walks you through adding SimplerDirectMediaLayer to your project and writing your first application.

---

## Dependencies

SDML wraps SDL3 and two official SDL3 extension libraries. You need:

| Library | Purpose |
|---|---|
| **SDL3** | Core windowing, rendering, input |
| **SDL3_image** (SDL_image) | Loading image files (`IMG_Load`) |
| **SDL3_ttf** (SDL_ttf) | TrueType font rendering (`TTF_*`) |

On Windows you also need Arial (`arial.ttf`) present in `C:\Windows\Fonts\` — this is the font loaded at window creation time. If it is missing, the constructor throws a `FontNotLoadedException`.

---

## Linking (CMake example)

```cmake
target_include_directories(MyApp PRIVATE includes)
target_link_libraries(MyApp PRIVATE SDL3 SDL3_image SDL3_ttf)
```

---

## Header includes

```cpp
#include "SDL/Window.hpp"    // Window class
#include "SDL/Widgets.hpp"   // All widget classes
```

Both headers bring in the `SimplerDirectMediaLayer` namespace.

---

## Initialisation

Initialisation is **automatic**. The first `Window` object you construct calls `SDL_Init(SDL_INIT_VIDEO)` and `TTF_Init()` exactly once. Subsequent windows reuse the already-initialised subsystem.

```cpp
using namespace SimplerDirectMediaLayer;

Window win;                          // 640×480, title "window"
Window win("My App");                // 640×480, custom title
Window win("My App", 1280, 720);     // custom title and size
```

---

## Minimal game loop

```cpp
#include "SDL/Window.hpp"
#include "SDL/Widgets.hpp"
using namespace SimplerDirectMediaLayer;

int main()
{
    Window win("My App", 800, 600);

    bool running = true;
    while (running)
    {
        // 1. Poll all pending events
        while (win.pollEvent())
        {
            if (win.getEvent().type == QUIT)
                running = false;
        }

        // 2. Clear the frame
        win.fill(0x000000);   // black background

        // 3. Draw your scene / widgets
        win.drawWidgets();

        // 4. Present the frame
        win.render();
    }

    return 0;   // Window destructor cleans up SDL automatically
}
```

### Loop responsibilities

| Step | Method | Notes |
|---|---|---|
| Poll | `pollEvent()` | Returns `true` while events remain; also dispatches widget callbacks internally |
| Clear | `fill(color)` or `clear()` | `clear()` fills with black (0x000000) |
| Draw | `drawWidgets()` | Iterates the widget list and calls each widget's draw function |
| Present | `render()` | Calls `SDL_RenderPresent` to flip the back buffer |

---

## Shutdown

When the last `Window` is destroyed (either by going out of scope or by calling `win.destroy()` explicitly), SDML calls `SDL_Quit()` and `TTF_Quit()` automatically.

```cpp
win.destroy();   // explicit early shutdown; destructor is still safe to call after this
```

---

## Common exceptions thrown at startup

| Exception | Cause |
|---|---|
| `Window::WindowNotCreatedException` | `SDL_CreateWindow` returned `nullptr` |
| `Window::RendererNotCreatedException` | `SDL_CreateRenderer` returned `nullptr` |
| `Window::FontNotLoadedException` | `arial.ttf` not found in `FONTS_DIR` |

All three derive from `std::exception` and can be caught with a single `catch (std::exception& e)` block.
