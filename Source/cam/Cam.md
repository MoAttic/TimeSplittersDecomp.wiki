<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Marker) | [Up](Home) | [Next](Chr)

# Cam

Source: `src/cam/cam.c`

## Data

### struct CamVec

```c
struct CamVec
```

No docblock yet.

### struct CamProp

```c
struct CamProp
```

No docblock yet.

### struct CamPlayer

```c
struct CamPlayer
```

No docblock yet.

## Functions

### camRestart

```c
void camRestart(void);
```

Restarts the camera module by returning to mode 0.

### camReset

```c
void camReset(void);
```

Resets the camera module, the same as a restart.

### camEnd

```c
void camEnd(void);
```

Ends the camera module. Does nothing.

### camSetMode

```c
void camSetMode(int mode);
```

Sets the camera mode.

Parameters:

- `mode`: New camera mode.

### camGetMode

```c
int camGetMode(void);
```

Gets the camera mode.

Returns: The current camera mode.

### camTick

```c
void camTick(void);
```

Updates the camera of the current player each frame. Builds the look target from the player position and view angles and uses the world up vector.

---

## Related

- Uses: none
- Used By: none
- Related Blobs: none
