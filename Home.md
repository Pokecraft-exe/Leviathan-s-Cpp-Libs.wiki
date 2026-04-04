# SimplerDirectMediaLayer — Wiki

**SimplerDirectMediaLayer** (SDML) is a C++ wrapper library built on top of **SDL3** (Simple DirectMedia Layer 3). It lives inside the `SimplerDirectMediaLayer` namespace and provides a high-level, object-oriented API for creating windows, drawing primitives, and managing a widget-based GUI — all without writing raw SDL3 boilerplate.

---

## Repository layout

```
pokecraft-exe-leviathan-s-cpp-libs/
├── includes/
│   ├── Iterables/
│   │   └── LinkedList.hpp        ← Internal doubly-linked list
│   └── SDL/
│       ├── Window.hpp            ← Window class declaration
│       ├── Widgets.hpp           ← All widget class declarations
│       └── SDL3/                 ← Vendored SDL3 headers
└── src/
    ├── Iterables/
    │   └── LinkedList.cpp
    └── SDL/
        ├── Window.cpp            ← Window implementation
        └── Widget.cpp            ← Widget implementations
```

---

## Articles

| Topic | Description |
|---|---|
| [[Getting Started]] | Installation, linking, and your first window |
| [[Window]] | Full `Window` class reference |
| [[Drawing Primitives]] | Pixels, lines, rectangles, text |
| [[Event System]] | Polling events, mouse, keyboard, resize |
| [[Widget System Overview]] | How the widget pipeline works |
| [[BaseWidget]] | The base class all widgets inherit from |
| [[Widget Types and Flags]] | `WIDGET_TYPE` bitmask and `ANCHOR` enum |
| [[Label Widget]] | Rendering static text |
| [[Image Widget]] | Loading and displaying images |
| [[Button Widget]] | Clickable button with a callback |
| [[Entry Widget]] | Keyboard text input field |
| [[CheckBox Widget]] | Toggle checkbox |
| [[Scale Widget]] | Draggable slider |
| [[Panel Widget]] | Scrollable sub-window container |
| [[Anchor System]] | Responsive layout with anchors |
| [[SDL3 Subsystem Reference]] | Underlying SDL3 init flags used by SDML |

---

## Quick example

```cpp
#include "SDL/Window.hpp"
#include "SDL/Widgets.hpp"
using namespace SimplerDirectMediaLayer;

int main() {
    Window win("Hello SDML", 800, 600);

    Label lbl("Hello, World!", 0xFF0000, 100, 100);
    lbl.attach(win);

    Button btn("Click me", 100, 140, 120, 30, 0x00AAFF,
        [](void*) -> int { /* handle click */ return 0; }, nullptr);
    btn.attach(win);

    bool running = true;
    while (running) {
        while (win.pollEvent()) {
            if (win.getEvent().type == QUIT) running = false;
        }
        win.fill(0xFFFFFF);
        win.drawWidgets();
        win.render();
    }
    return 0;
}
```

---

## Key design decisions

- **Automatic SDL init / quit** — `Window` tracks all live instances via a static list and calls `SDL_Init` / `SDL_Quit` / `TTF_Init` / `TTF_Quit` exactly once.
- **Widget ownership** — Widgets hold a pointer back to their parent `Window`. When a widget is destroyed its destructor removes itself from the parent's widget list.
- **Callback-based interaction** — Clicks, drags, and keyboard input are dispatched through plain function pointers (`FUNCTION_CALL*`, `DRAG_CALL*`), keeping the API C-compatible.
- **Font** — Text rendering relies on **SDL_ttf** with Arial at 48 pt (loaded from `C:\Windows\Fonts\` on Windows).
