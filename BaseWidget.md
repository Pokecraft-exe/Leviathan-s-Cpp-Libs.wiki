# BaseWidget

`SimplerDirectMediaLayer::BaseWidget` is the abstract base class for every widget in the library. All concrete widget classes inherit from it.

---

## Header

```cpp
#include "SDL/Widgets.hpp"
```

---

## Public members

| Member | Type | Default | Description |
|---|---|---|---|
| `parent` | `Window*` | `nullptr` | Pointer to the window this widget is attached to |
| `draw` | `DRAW_CALL*` | `nullptr` | Rendering function set by each concrete widget's constructor |
| `drag` | `DRAG_CALL*` | `nullptr` | Internal drag handler (overridden by `Scale`) |
| `onClick` | `FUNCTION_CALL*` | `nullptr` | Called when the widget is clicked (CLICKABLE widgets) |
| `onClickPtr` | `void*` | `nullptr` | Context pointer passed to `onClick` |
| `onDrag` | `DRAG_CALL*` | `nullptr` | User-supplied drag callback (DRAGGABLE widgets) |
| `keyboardValue` | `std::string` | `""` | Accumulates keyboard input for KBTYPABLE widgets |
| `x` | `int` | `0` | Widget X position (relative to anchor) |
| `y` | `int` | `0` | Widget Y position (relative to anchor) |
| `sizex` | `int` | `0` | Widget width in pixels |
| `sizey` | `int` | `0` | Widget height in pixels |
| `Type` | `int` | `NULL_TYPE` | Bitmask of `WIDGET_TYPE` flags |
| `anchor` | `ANCHOR` | `NORTH_WEST` | Anchor point for responsive layout |
| `id` | `size_t` | `0` | Position in the parent window's widget list (assigned by `attach`) |
| `visible` | `bool` | `true` | When `false`, skipped by `drawWidgets()` and event dispatch |

---

## Constructors

```cpp
BaseWidget();
BaseWidget(const BaseWidget& b);   // copy constructor; copies all fields
BaseWidget(DRAW_CALL* draw,
           int x, int y,
           int sizex, int sizey,
           ANCHOR anchor,
           size_t id,
           void* ptr);
```

Concrete widget subclasses call this constructor implicitly through their own constructors.

---

## `attach(Window& w)`

```cpp
void attach(Window& w);
```

Registers the widget with a window:

1. Sets `id = w.widgets.size()` (the index this widget will occupy).
2. Pushes `this` pointer into `w.widgets`.
3. Sets `parent = &w`.

After attaching, the widget participates in `drawWidgets()` and `pollEvent()` automatically.

```cpp
Label lbl("Hello", 0xFFFFFF, 10, 10);
lbl.attach(win);   // now part of win's widget list
```

---

## Destructor

```cpp
~BaseWidget();
```

If `parent != nullptr`, removes `this` from the parent's widget list via:

```cpp
parent->widgets.eraseIf([this](BaseWidget* w) { return w == this; });
```

This means a widget unregisters itself from its window when it is destroyed, preventing dangling pointer reads during `drawWidgets()` or `pollEvent()`.

---

## Coordinate system

`x` and `y` are **logical** positions — they are interpreted relative to the widget's anchor point. The actual on-screen (absolute) position is computed by `Window::getWidgetAbsolutPosition()` and passed to the `draw` function at render time. See [[Anchor System]] for details.

---

## Subclassing

To create a custom widget:

1. Inherit from `BaseWidget`.
2. Write a `static void myDraw(void* w, void* _this, int x, int y)` function.
3. In your constructor, assign `draw = myDraw` and set the `Type` bitmask and geometry fields.

```cpp
class MyWidget : public BaseWidget {
public:
    int myValue;
    MyWidget(int x, int y) {
        this->x     = x;
        this->y     = y;
        this->sizex = 50;
        this->sizey = 50;
        this->Type  = WIDGET_TYPE::CLICKABLE;
        this->draw  = myDraw;
    }
    static myDraw(void* w, void* _this, int px, int py) {
        ((Window*)w)->drawRect(px, py, 50, 50, 0xFF00FF);
    }
};
```
