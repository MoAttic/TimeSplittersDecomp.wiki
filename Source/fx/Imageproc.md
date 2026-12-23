<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Decal) | [Up](Home) | [Next](Particle)

# Imageproc

Source: `src/fx/imageproc.c`

## Data

### struct Window

```c
struct Window
```

No docblock yet.

## Functions

### ipSetScreenAsTexture

```c
void ipSetScreenAsTexture(int page);
```

Points texture state at a screen buffer page so it can be sampled.

Parameters:

- `page`: Screen page index.

### ipSetCurScreenAsTexture

```c
void ipSetCurScreenAsTexture(void);
```

Uses the current screen buffer as the texture.

### ipSetLastScreenAsTexture

```c
void ipSetLastScreenAsTexture(void);
```

Uses the previous frame screen buffer as the texture.

### ipSetZBAsTexture

```c
void ipSetZBAsTexture(void);
```

Uses the depth buffer as the texture.

### ipDefocus

```c
void ipDefocus(void);
```

Applies a defocus blur by drawing the screen over itself.

### ipMotionBlur

```c
void ipMotionBlur(int alpha);
```

Applies a motion blur by blending the previous frame over the screen.

Parameters:

- `alpha`: Blend alpha of the old frame.

### ipViewZB

```c
void ipViewZB(void);
```

Draws the depth buffer to the screen for debugging.

---

## Related

- Uses: [ImageprocLayout](ImageprocLayout)
- Used By: none
- Related Blobs: none
