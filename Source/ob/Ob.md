<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Move) | [Up](Home) | [Next](Pad)

# Ob

Source: `src/ob/ob.c`

## Data

### struct ObModel

```c
struct ObModel
```

No docblock yet.

### struct ObInst

```c
struct ObInst
```

No docblock yet.

### struct Light

```c
struct Light
```

No docblock yet.

### struct LightTest

```c
struct LightTest
```

No docblock yet.

### struct Lighting

```c
struct Lighting
```

No docblock yet.

### struct LitInst

```c
struct LitInst
```

No docblock yet.

## Functions

### v3Normalize

```c
void v3Normalize(float *dst, const float *src);
```

No docblock yet.

### v3NormalizeFaster

```c
void v3NormalizeFaster(float *dst, const float *src);
```

No docblock yet.

### bglightRestart

```c
void bglightRestart(void);
```

No docblock yet.

### bglightReset

```c
void bglightReset(void);
```

No docblock yet.

### bglightAdd

```c
void bglightAdd(ObModel **ob);
```

No docblock yet.

### bglightGet

```c
void bglightGet(LitInst *inst, float *pos, LightTest **first, LightTest **second);
```

No docblock yet.

### bgBulletGetClosest

```c
ObBullet *bgBulletGetClosest(ObInst *inst, float *pos, float *strength);
```

No docblock yet.

---

## Related

- Uses: [ObLayout](ObLayout), [Ps2Regs](Ps2Regs)
- Used By: none
- Related Blobs: none
