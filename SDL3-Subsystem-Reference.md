# SDL3 Subsystem Reference

SDML builds directly on top of SDL3 (Simple DirectMedia Layer 3). This page documents the SDL3 subsystems that SDML initialises, the SDL3 APIs it uses internally, and how the vendored SDL3 headers in `includes/SDL/SDL3/` map to those usages.

---

## Automatically initialised subsystems

`Window`'s constructor calls:

```cpp
SDL_Init(SDL_INIT_VIDEO);
TTF_Init();
```

Only the **video** subsystem is enabled. SDL3's other subsystems (audio, joystick, haptic, sensor, camera) are **not** initialised by SDML. If you need them, call `SDL_InitSubSystem(flags)` manually after creating your first `Window`.

### SDL3 init flag reference

| Flag | Value | Implies | Description |
|---|---|---|---|
| `SDL_INIT_VIDEO` | `0x00000020` | `SDL_INIT_EVENTS` | Display, window, and 2-D rendering |
| `SDL_INIT_AUDIO` | `0x00000010` | `SDL_INIT_EVENTS` | Audio playback and recording |
| `SDL_INIT_EVENTS` | `0x00004000` | — | Event queue (automatically enabled by VIDEO) |
| `SDL_INIT_JOYSTICK` | `0x00000200` | `SDL_INIT_EVENTS` | Joystick input |
| `SDL_INIT_GAMEPAD` | `0x00002000` | `SDL_INIT_JOYSTICK` | Gamepad (high-level joystick) input |
| `SDL_INIT_HAPTIC` | `0x00001000` | — | Rumble / force-feedback |
| `SDL_INIT_SENSOR` | `0x00008000` | `SDL_INIT_EVENTS` | Gyro / accelerometer sensors |
| `SDL_INIT_CAMERA` | `0x00010000` | `SDL_INIT_EVENTS` | Camera / webcam capture |

---

## SDL3 APIs used by SDML

### Window and renderer (`SDL.h`, `SDL_init.h`)

| SDL3 function | SDML usage |
|---|---|
| `SDL_Init(flags)` | Called once by the first `Window` constructor |
| `SDL_Quit()` | Called by the last `Window` destructor |
| `SDL_CreateWindow(title, w, h, flags)` | `Window::createWindow` |
| `SDL_DestroyWindow(window)` | `Window::destroy` |
| `SDL_CreateRenderer(window, index)` | `Window::createWindow` |
| `SDL_DestroyRenderer(renderer)` | `Window::destroy` |
| `SDL_SetWindowTitle(window, title)` | `Window::setName` |
| `SDL_SetWindowSize(window, w, h)` | `Window::setSize` |
| `SDL_SyncWindow(window)` | `Window::setSize` — ensures size is applied |
| `SDL_SetWindowFullscreen(window, flag)` | `Window::setFullScreen` / `setWindowed` |
| `SDL_SetWindowIcon(window, surface)` | `Window::setIcon` |
| `SDL_GetWindowPosition(window, &x, &y)` | `Window::pollEvent` (resize handler) |
| `SDL_LoadBMP(path)` | `Window::setIcon` — loads icon from BMP |
| `SDL_WarpMouseInWindow(window, x, y)` | `Window::setMousePos` |
| `SDL_ShowCursor()` / `SDL_HideCursor()` | `Window::showCursor` / `hideCursor` |

### Rendering (`SDL.h`)

| SDL3 function | SDML usage |
|---|---|
| `SDL_SetRenderDrawColor(r, g, b, a)` | `Window::setColor` and all draw methods |
| `SDL_RenderClear(renderer)` | `Window::fill` |
| `SDL_RenderPresent(renderer)` | `Window::render` |
| `SDL_RenderPoint(renderer, x, y)` | `Window::fastPutPixel`, `putPixel` |
| `SDL_RenderLine(renderer, x1, y1, x2, y2)` | `Window::drawLine` |
| `SDL_RenderFillRect(renderer, &rect)` | `Window::drawRect` |
| `SDL_RenderTexture(renderer, tex, src, dst)` | `Window::drawString`, `Image` draw |
| `SDL_RenderReadPixels(renderer, &rect)` | `Window::getPixel` |
| `SDL_CreateTextureFromSurface(renderer, surface)` | `Window::drawString`, `Image` draw |
| `SDL_DestroyTexture(texture)` | `Window::drawString` (per-frame cleanup) |

### Surface management (`SDL.h`)

| SDL3 function | SDML usage |
|---|---|
| `SDL_DestroySurface(surface)` | `Image` destructor; `Window::drawString` cleanup |

### Mouse input (`SDL_mouse.h`)

| SDL3 function | SDML usage |
|---|---|
| `SDL_GetMouseState(&x, &y)` | `pollEvent` (hit-testing); `Scale::clickScale` |

### Keyboard input (`SDL_keyboard.h`, `SDL_keycode.h`)

| SDL3 function | SDML usage |
|---|---|
| `SDL_GetKeyName(keycode)` | `pollEvent` (KBTYPABLE input accumulation) |

### Events (`SDL_events.h` via `SDL.h`)

| SDL3 function | SDML usage |
|---|---|
| `SDL_PollEvent(&event)` | `Window::pollEvent` |

---

## SDL3_ttf (`SDL_ttf.h`)

SDL3_ttf provides TrueType font rendering. SDML uses it for all text output.

| SDL3_ttf function | SDML usage |
|---|---|
| `TTF_Init()` | First `Window` constructor |
| `TTF_Quit()` | Last `Window` destructor |
| `TTF_OpenFont(path, pt)` | `Window::createWindow` — loads Arial at 48 pt |
| `TTF_CloseFont(font)` | `Window::destroy` |
| `TTF_RenderText_Blended(font, text, len, color)` | `Window::drawString` |

Font path is platform-specific:

```cpp
#if defined(_WIN32) || defined(_WIN64)
constexpr char FONTS_DIR[] = "C:\\Windows\\Fonts\\";
#endif
```

Only Windows is currently handled. On other platforms `FONTS_DIR` is not defined, so the font path must be provided via another mechanism.

---

## SDL3_image (`SDL_image.h`)

SDL3_image provides multi-format image loading. Used exclusively by the `Image` widget.

| SDL3_image function | SDML usage |
|---|---|
| `IMG_Load(path)` | `Image` constructor — loads any supported format into an `SDL_Surface` |

---

## Vendored headers

All SDL3 headers are vendored under `includes/SDL/SDL3/`. The full list includes:

```
SDL.h                   — Master include (pulls in all sub-headers)
SDL_assert.h            — Assertion macros
SDL_asyncio.h           — Asynchronous I/O
SDL_atomic.h            — Atomic operations
SDL_bits.h              — Bit-manipulation utilities
SDL_blendmode.h         — Blend mode enums for rendering
SDL_camera.h            — Camera / webcam capture
SDL_clipboard.h         — Clipboard read/write
SDL_cpuinfo.h           — CPU feature detection (SIMD, core count, cache size)
SDL_dialog.h            — Native file/folder dialog boxes
SDL_endian.h            — Byte-order utilities
SDL_error.h             — SDL_GetError / SDL_SetError
SDL_filesystem.h        — Path queries, directory enumeration
SDL_guid.h              — GUID type and helpers
SDL_haptic.h            — Force-feedback / rumble
SDL_hidapi.h            — Raw HID device access
SDL_init.h              — SDL_Init / SDL_Quit and subsystem flags
SDL_keyboard.h          — Keyboard state and queries
SDL_keycode.h           — SDL_Keycode enum
SDL_loadso.h            — Dynamic library loading
SDL_locale.h            — Locale / language queries
SDL_log.h               — Categorised logging
SDL_main.h              — Platform-specific main() abstraction
SDL_messagebox.h        — Native message box dialogs
SDL_metal.h             — Metal rendering layer (macOS/iOS)
SDL_misc.h              — SDL_OpenURL and other misc utilities
SDL_mouse.h             — Mouse state, cursors, relative mode
SDL_mutex.h             — Mutex, semaphore, condition variable, read-write lock
SDL_opengles.h          — OpenGL ES 1.x integration
SDL_opengles2.h         — OpenGL ES 2.x integration
SDL_pen.h               — Stylus / pen input
SDL_platform.h          — Platform detection macros
SDL_power.h             — Battery state queries
SDL_process.h           — Child process creation
SDL_properties.h        — Key-value property bag for SDL objects
SDL_rect.h              — SDL_Rect, SDL_FRect, SDL_Point geometry
SDL_scancode.h          — SDL_Scancode enum (physical key layout)
SDL_sensor.h            — Gyroscope / accelerometer
SDL_storage.h           — Virtual filesystem / storage abstraction
SDL_system.h            — Platform-specific system functions
SDL_thread.h            — Threads, thread-local storage
SDL_time.h              — Date/time types and queries
SDL_timer.h             — High-resolution timers and delay
SDL_touch.h             — Multi-touch input
SDL_tray.h              — System tray icons and menus
SDL_version.h           — SDL version macros
SDL_vulkan.h            — Vulkan surface creation helpers
```

SDML itself only includes `SDL.h` (the master header) and `SDL_ttf.h`. The remaining headers are available for direct use if you need lower-level SDL3 access beyond what SDML exposes.
