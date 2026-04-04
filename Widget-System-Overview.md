# Widget System Overview

The SDML widget system is a lightweight, pointer-based GUI toolkit. Widgets are plain C++ objects that hold layout, state, and function pointers. The `Window` class owns a flat list of widget pointers and drives rendering and interaction for all of them.

---

## Architecture

```
Window
│
├── widgets: LinkedList<BaseWidget*>
│   ├── [0] Label*
│   ├── [1] Button*
│   ├── [2] Entry*
│   └── ...
│
└── focused: BaseWidget*   (currently focused widget, or nullptr)
```

Every widget class inherits from `BaseWidget`. The `Window` deals exclusively with `BaseWidget*` pointers; widget-specific behaviour is accessed through stored function pointers (`draw`, `onClick`, `drag`, `onDrag`).

---

## Widget lifecycle

### 1. Construction

Instantiate any concrete widget class. The constructor sets its geometry, stores callback pointers, and sets the appropriate `WIDGET_TYPE` flags.

```cpp
Button btn("OK", 100, 200, 80, 30, 0x4488FF, myCallback, &myData);
```

### 2. Attachment

Call `attach(Window&)` to register the widget with a window. This:
- assigns the widget's `id` (equal to the current widget count),
- pushes a pointer to the widget into `window.widgets`,
- stores a back-pointer `parent = &window`.

```cpp
btn.attach(win);
```

### 3. Rendering

Every frame, `Window::drawWidgets()` iterates the widget list. For each visible widget it resolves the absolute position (via `getWidgetAbsolutPosition`, which applies the [[Anchor System]] offset) and invokes the widget's `draw` function pointer:

```cpp
b->draw(this, b, absX, absY);
```

Each concrete widget provides its own `draw` implementation (a free function stored in `BaseWidget::draw`).

### 4. Interaction

`Window::pollEvent()` handles all interaction. See [[Event System]] for full details.

### 5. Destruction

When a widget's destructor runs it removes itself from the parent window's widget list:

```cpp
parent->widgets.eraseIf([this](BaseWidget* w) { return w == this; });
```

This means widgets can safely be destroyed at any time without dangling pointers in the widget list.

---

## Callback signatures

Three function pointer types define the interaction API:

```cpp
typedef void DRAW_CALL(void* window, void* widget, int x, int y);
typedef int  FUNCTION_CALL(void* widgetOrData);
typedef int  DRAG_CALL(void* widget, int mouseX, int mouseY);
```

| Type | Used for |
|---|---|
| `DRAW_CALL` | Widget rendering; stored in `BaseWidget::draw` |
| `FUNCTION_CALL` | Click callbacks; stored in `BaseWidget::onClick` |
| `DRAG_CALL` | Drag movement; stored in `BaseWidget::drag` (internal) and `BaseWidget::onDrag` (user-supplied) |

All callbacks receive `void*` and cast internally to avoid templating. The companion pointer `onClickPtr` (a `void*`) holds whatever context the callback needs.

---

## Widget type flags

The `WIDGET_TYPE` bitmask controls which interaction paths `pollEvent` activates for a widget. See [[Widget Types and Flags]] for details.

---

## Visibility

```cpp
widget.visible = true;   // default
widget.visible = false;  // excluded from drawWidgets() and event hit-testing
```

Setting `visible = false` is a lightweight way to hide a widget without detaching it.

---

## Widget classes at a glance

| Class | Flags | Description |
|---|---|---|
| `Label` | none | Static text |
| `Image` | none | Loaded image file |
| `Button` | `CLICKABLE` | Text button with click callback |
| `Entry` | `FOCUSABLE \| KBTYPABLE` | Text input field |
| `CheckBox` | `CLICKABLE` | Toggle checkbox (extends `Button`) |
| `Scale` | `DRAGGABLE \| FOCUSABLE \| CLICKABLE` | Slider / range control |
| `Panel` | — | Scrollable sub-container (wraps a virtual `Window`) |
