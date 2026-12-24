<!-- cakeunbake:generated, do not edit by hand -->

[Prev](roomlight.md) | [Up](../../Home.md) | [Next](starfield.md)

# specialfx

Source: `src/fx/specialfx.c`

## Data

None.

## Functions

### specialfxPreload

```c
void specialfxPreload(void);
```

Preloads the textures used by special effects.

Behavior:

- Preloads props 294 to 307 and the electric and blast textures.

### specialfxRestart

```c
void specialfxRestart(void);
```

Restarts the special effect system and clears every slot.

Behavior:

- Marks all 56 effect and 14 spawn slots free and looks up the two effect texture numbers. Callers MUST preload the textures first.

### specialfxReset

```c
void specialfxReset(void);
```

Resets the special effect system for a new level.

Behavior:

- Calls specialfxRestart.

### specialfxEnd

```c
void specialfxEnd(void);
```

Ends the special effect system.

Behavior:

- Calls specialfxFree on every effect slot.

### specialfxCreate

```c
void *specialfxCreate(int type, const float *pos, const float *dir, const float *vel, int room, int owner, void *arg, int group);
```

Creates a special effect of a type.

Behavior:

- Fills fxgroups[group] and creates the props and particle systems of the type.

Parameters:

- `type`: Effect type.
- `pos`: Start position.
- `dir`: Facing direction.
- `vel`: Start velocity.
- `room`: Room index.
- `owner`: Owner of the effect.
- `arg`: Type specific argument.
- `group`: Group index.

Returns: The new effect, or null when none is free.

---

## Related

- Uses: [specialfx_layout](../../include/specialfx_layout.md)
- Used By: none
- Related Blobs: none
