<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Gui) | [Up](Home) | [Next](Mcseq)

# Loading

Source: `src/front/loading.c`

## Data

### struct DemoStart

```c
struct DemoStart
```

No docblock yet.

### struct PlayerView

```c
struct PlayerView
```

No docblock yet.

### struct Window

```c
struct Window
```

No docblock yet.

### struct TexName

```c
struct TexName
```

No docblock yet.

### struct MenuFont

```c
struct MenuFont
```

No docblock yet.

## Functions

### loadingReset

```c
void loadingReset(void);
```

Resets the loading screen state.

### loadingPreload

```c
void loadingPreload(void);
```

Queues the loading screen textures.

### loadingTick

```c
void loadingTick(void);
```

Per frame update of the loading screen, which picks the language art and starts the attract demo.

### loadingGfx

```c
void loadingGfx(void);
```

Draws the loading screen.

---

## Related

- Uses: none
- Used By: none
- Related Blobs: none
