<!-- cakeunbake:generated, do not edit by hand -->

[Prev](decal.md) | [Up](../../Home.md) | [Next](particle.md)

# imageproc

Source: `src/fx/imageproc.c`

## Data

None.

## Functions

### ipSetScreenAsTexture

```c
void ipSetScreenAsTexture(int page);
```

Points texture state at a screen buffer page so it can be sampled.

Behavior:

- Queues one 112 byte VIF packet from memdbAlloc that selects a 16 bit texture, 640 pixels wide, at the page and kicks it through the gfxtag cursor.

Parameters:

- `page`: GS page of the buffer: 0 and 40 are the frame buffers, 80 is the depth buffer.

### ipSetCurScreenAsTexture

```c
void ipSetCurScreenAsTexture(void);
```

Uses the current screen buffer as the texture.

Behavior:

- Selects page 0 when lastfrbuf is odd, else page 40.

### ipSetLastScreenAsTexture

```c
void ipSetLastScreenAsTexture(void);
```

Uses the previous frame screen buffer as the texture.

Behavior:

- Selects page 40 when lastfrbuf is odd, else page 0.

### ipSetZBAsTexture

```c
void ipSetZBAsTexture(void);
```

Uses the depth buffer as the texture.

Behavior:

- Selects page 80.

### ipDefocus

```c
void ipDefocus(void);
```

Blurs the screen window by drawing it over itself with a one pixel offset.

Behavior:

- Draws three blended copies of the current screen inside window: shifted right, shifted down, then shifted right again.

### ipMotionBlur

```c
void ipMotionBlur(int alpha);
```

Applies a motion blur by blending the previous frame over the window.

Behavior:

- Draws the previous screen buffer over window with a grey vertex colour.

Parameters:

- `alpha`: Blend alpha of the old frame; only the low 8 bits are used.

### ipViewZB

```c
void ipViewZB(void);
```

Draws the depth buffer to the screen for debugging.

Behavior:

- Copies the depth page in 32 pixel tiles, 20 wide and 7 high (8 on EU), swapping each pair of neighbouring tiles on both axes.

---

## Related

- Uses: [include/game](../../include/game.md)
- Used By: none
- Related Blobs: none
