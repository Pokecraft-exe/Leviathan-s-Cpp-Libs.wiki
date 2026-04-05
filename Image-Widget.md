# Image Widget

`SimplerDirectMediaLayer::Image` loads an image file from disk and renders it at a fixed position. It has no interactive flags.

---

## Header

```cpp
#include "SDL/Widgets.hpp"
```

This header also includes `<SDL3/SDL_image.h>`, which provides `IMG_Load`.

---

## Class definition

```cpp
class Image : public BaseWidget {
public:
    Image() {}
    Image(std::string image, int x, int y);
    SDL_Surface* image = nullptr;
    ~Image() {
        SDL_DestroySurface(image);
    }
};
```

---

## Constructor

```cpp
Image(std::string image, int x, int y);
```

| Parameter | Type | Description |
|---|---|---|
| `image` | `std::string` | Filesystem path to the image file |
| `x` | `int` | X position (relative to anchor) |
| `y` | `int` | Y position (relative to anchor) |

The constructor:
1. Calls `IMG_Load(path)` to load the image into an `SDL_Surface`.
2. Sets `sizex = image->w` and `sizey = image->h` from the surface dimensions — so the bounding box exactly matches the image.
3. Assigns the internal `drawImage` draw function.

**Supported formats** are whatever SDL3_image was compiled with (typically PNG, JPG, BMP, GIF, TGA, and more).

---

## Fields

| Field | Type | Description |
|---|---|---|
| `image` | `SDL_Surface*` | The loaded pixel data. Freed in the destructor via `SDL_DestroySurface`. |

---

## Rendering

```cpp
void drawImage(void* w, void* _this, int x, int y) {
    SDL_FRect base = { 0.0f, 0.0f, (float)img->sizex, (float)img->sizey };
    SDL_FRect rect = { (float)x,   (float)y,   (float)img->sizex, (float)img->sizey };
    SDL_Texture* tex = SDL_CreateTextureFromSurface(renderer, img->image);
    SDL_RenderTexture(renderer, tex, &base, &rect);
}
```

> ⚠️ **Performance warning:** The current implementation calls `SDL_CreateTextureFromSurface` on **every frame**, which uploads the image to the GPU on every draw call. This is explicitly marked with a `#warning` in the source. For anything other than prototype use, cache the `SDL_Texture*` instead of repeatedly converting from the surface.

---

## Destructor

```cpp
~Image();
```

Calls `SDL_DestroySurface(image)` to free the CPU-side pixel data. If you pre-cache a texture, you are responsible for destroying it separately.

---

## Usage

```cpp
Image logo("assets/logo.png", 50, 50);
logo.attach(win);
```

---

## Interaction flags

| Flag | Set? |
|---|---|
| `CLICKABLE` | ✗ |
| `KBTYPABLE` | ✗ |
| `FOCUSABLE` | ✗ |
| `DRAGGABLE` | ✗ |

`Image` has `Type = NULL_TYPE`. It is completely passive.

---

## Known issues and recommendations

| Issue | Recommendation |
|---|---|
| Texture recreated every frame | Store an `SDL_Texture*` and call `SDL_CreateTextureFromSurface` once, then use `SDL_DestroyTexture` in the destructor |
| `IMG_Load` fails silently | Check `image->image == nullptr` after construction and handle the error |
| No scaling control | The image is always rendered at its natural resolution (`sizex × sizey`) |
