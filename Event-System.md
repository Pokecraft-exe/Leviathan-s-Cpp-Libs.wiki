# Event System

Event processing in SDML is centralised inside `Window::pollEvent()`. A single call pumps the SDL3 event queue and automatically dispatches interactions to the appropriate widgets.

---

## Polling

```cpp
bool Window::pollEvent();
```

Returns `true` as long as there is at least one pending event in the SDL queue (mirrors `SDL_PollEvent`). Returns `false` (and `0`) when the queue is empty.

Call it in a loop at the start of every frame:

```cpp
while (win.pollEvent()) {
    if (win.getEvent().type == QUIT) running = false;
}
```

The raw `SDL_Event` that was just processed is accessible via `win.getEvent()` at any point after the call.

---

## Predefined event constants

These constants are declared in `Window.hpp` for convenience, mapping directly to their SDL3 equivalents:

| Constant | SDL3 value | Meaning |
|---|---|---|
| `QUIT` | `SDL_EVENT_QUIT` | User closed the window |
| `KEYDOWN` | `SDL_EVENT_KEY_DOWN` | A key was pressed |
| `KEYUP` | `SDL_EVENT_KEY_UP` | A key was released |
| `MOUSEMOTION` | `SDL_EVENT_MOUSE_MOTION` | Mouse moved |
| `MOUSEPRESSED` | `SDL_EVENT_MOUSE_BUTTON_DOWN` | Mouse button pressed |
| `MOUSERELEASED` | `SDL_EVENT_MOUSE_BUTTON_UP` | Mouse button released |
| `GUI_BUTTONPRESSED` | `0x9345` | Reserved for custom button events |

---

## Mouse button press — `MOUSEPRESSED`

When a left-button press is detected, `pollEvent` queries `SDL_GetMouseState` to get the cursor position and then iterates the widget list in order. For each widget it:

1. Computes the widget's absolute on-screen position via `getWidgetAbsolutPosition` (respecting the [[Anchor System]]).
2. **If `CLICKABLE`** — tests whether the cursor is inside the widget's bounding box. If yes, calls `widget->onClick(widget->onClickPtr)` and breaks.
3. **If `FOCUSABLE`** — tests the same bounding box. If yes, sets `Window::focused = widget` and breaks.
4. Sets `isMouseDown = true`.

> Widgets are checked in list order (insertion order). The first matching widget wins; subsequent widgets in the same area are not evaluated.

---

## Mouse button release — `MOUSERELEASED`

Sets `isMouseDown = false`. No widget callbacks are triggered on release.

---

## Mouse motion — `MOUSEMOTION`

If `isMouseDown` is `true` **and** a widget is currently focused **and** the focused widget has the `DRAGGABLE` flag:

1. Calls `focused->drag(focused, e.motion.x, e.motion.y)` — the internal drag handler that updates the widget's value/position.
2. Calls `focused->onDrag(focused, e.motion.x, e.motion.y)` — the user-supplied drag callback.

---

## Key press — `KEYDOWN`

If a widget with the `KBTYPABLE` flag is focused:

- **Scancode 42** (Backspace) — removes the last character from `focused->keyboardValue`.
- **Any other key** — appends `SDL_GetKeyName(e.key.key)` to `focused->keyboardValue`.

> `SDL_GetKeyName` returns a human-readable string (e.g., `"A"`, `"Space"`, `"Return"`). The Entry widget's value therefore accumulates these name strings, not raw characters.

---

## Window resize — `SDL_EVENT_WINDOW_RESIZED`

When the window is resized, `pollEvent` automatically calls `setSize(newWidth, newHeight)` to update the internal `SCREEN_WIDTH` / `SCREEN_HEIGHT` fields. This ensures the [[Anchor System]] recalculates widget positions correctly on the next draw call.

---

## Accessing the raw event

```cpp
SDL_Event& win.getEvent();
```

Returns a reference to the `SDL_Event` struct last filled by `SDL_PollEvent`. You can inspect any SDL3 event field:

```cpp
while (win.pollEvent()) {
    SDL_Event& e = win.getEvent();
    if (e.type == KEYDOWN) {
        SDL_Keycode key = e.key.key;
        // ...
    }
}
```

---

## Event dispatch summary

```
pollEvent()
│
├─ MOUSEPRESSED (left button)
│   ├─ iterate widgets
│   │   ├─ CLICKABLE widget under cursor → onClick() → break
│   │   └─ FOCUSABLE widget under cursor → focused = widget → break
│   └─ isMouseDown = true
│
├─ MOUSERELEASED → isMouseDown = false
│
├─ MOUSEMOTION
│   └─ focused != nullptr && isMouseDown && DRAGGABLE
│       ├─ drag() (internal)
│       └─ onDrag() (user callback)
│
├─ KEYDOWN
│   └─ focused != nullptr && KBTYPABLE
│       ├─ scancode 42 → pop_back keyboardValue
│       └─ other → append key name
│
└─ WINDOW_RESIZED → setSize(newW, newH)
```
