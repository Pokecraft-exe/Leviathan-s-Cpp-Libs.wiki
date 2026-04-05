# Button Widget

`SimplerDirectMediaLayer::Button` is a clickable, labelled rectangular button. When clicked, it invokes a user-supplied callback function.

---

## Header

```cpp
#include "SDL/Widgets.hpp"
```

---

## Class definition

```cpp
class Button : public BaseWidget {
public:
    Button() {}
    Button(std::string text, int x, int y,
           int sizex, int sizey,
           uint32_t color,
           FUNCTION_CALL* OnClick, void* ptr);
    std::string text  = "";
    uint32_t    color = 0;
};
```

---

## Constructor

```cpp
Button(std::string text,
       int x, int y,
       int sizex, int sizey,
       uint32_t color,
       FUNCTION_CALL* OnClick,
       void* ptr);
```

| Parameter | Type | Description |
|---|---|---|
| `text` | `std::string` | Label displayed on the button |
| `x`, `y` | `int` | Position (relative to anchor) |
| `sizex`, `sizey` | `int` | Button width and height in pixels |
| `color` | `uint32_t` | Fill color in `0xRRGGBB` |
| `OnClick` | `FUNCTION_CALL*` | Callback invoked on left-click |
| `ptr` | `void*` | Context pointer passed to `OnClick` |

The constructor stores all parameters and sets `Type = WIDGET_TYPE::CLICKABLE`.

---

## Fields

| Field | Type | Description |
|---|---|---|
| `text` | `std::string` | Button label (can be changed at runtime) |
| `color` | `uint32_t` | Background fill color |

Inherited from `BaseWidget`:
- `onClick` — stores `OnClick`
- `onClickPtr` — stores `ptr`

---

## Callback signature

```cpp
typedef int FUNCTION_CALL(void*);
```

The callback receives the `ptr` passed at construction. Return value is currently unused by the event system.

```cpp
int myCallback(void* data) {
    MyData* d = (MyData*)data;
    d->counter++;
    return 0;
}

Button btn("Click me", 100, 100, 120, 40, 0x3399FF, myCallback, &myData);
```

---

## Rendering

```cpp
void drawButton(void* w, void* _this, int x, int y) {
    // 1. Shadow / border rectangle (grey, slightly larger)
    win->drawRect(x - 2, y - 2, sizex + 2, sizey + 2, 0xAAAAAA);
    // 2. Filled button background
    win->drawRect(x, y, sizex, sizey, color);
    // 3. Label text (black, 0x000000)
    win->drawString(text, x, y, 0);
}
```

The visual appearance is:
- A light-grey (`0xAAAAAA`) shadow offset 2 px left and up, extending 2 px beyond the button bounds.
- A solid-color background rectangle.
- The label text rendered in black at the top-left corner of the button.

---

## Interaction flags

| Flag | Set? |
|---|---|
| `CLICKABLE` | ✓ |
| `KBTYPABLE` | ✗ |
| `FOCUSABLE` | ✗ |
| `DRAGGABLE` | ✗ |

On a left-click inside the bounding box, `pollEvent` calls `onClick(onClickPtr)`.

---

## Usage example

```cpp
int counter = 0;

auto increment = [](void* ptr) -> int {
    (*(int*)ptr)++;
    return 0;
};

Button btn("+1", 200, 200, 60, 30, 0x44BB44, increment, &counter);
btn.attach(win);
```

---

## Subclassing

`CheckBox` extends `Button` by adding a `checked` boolean and overriding the draw function and click callback. If you need a custom clickable widget, you can extend `Button` the same way.
