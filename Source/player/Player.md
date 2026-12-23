<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Pad) | [Up](Home) | [Next](Car)

# Player

Source: `src/player/player.c`

## Data

### struct PlayerWin

```c
struct PlayerWin
```

No docblock yet.

### struct StartRef

```c
struct StartRef
```

No docblock yet.

### struct StartLevel

```c
struct StartLevel
```

No docblock yet.

### struct StartPad

```c
struct StartPad
```

No docblock yet.

### struct RestartParms

```c
struct RestartParms
```

No docblock yet.

### struct RestartHud

```c
struct RestartHud
```

No docblock yet.

## Functions

### playerprintpos

```c
void playerprintpos(void);
```

No docblock yet.

### playerSetWindow

```c
void playerSetWindow(PlayerWin *w);
```

No docblock yet.

### playerSetStartGun

```c
void playerSetStartGun(PlayerStartGun *p);
```

No docblock yet.

### playerSetStartPos

```c
void playerSetStartPos(void *player);
```

No docblock yet.

### playerPreload

```c
void playerPreload(void);
```

No docblock yet.

### playerSetControls

```c
void playerSetControls(PscPlayer *p);
```

No docblock yet.

### playerRestart

```c
void playerRestart(void);
```

No docblock yet.

### playerReset

```c
void playerReset(void);
```

No docblock yet.

### playerClearGuns

```c
void playerClearGuns(PlayerPos *player);
```

No docblock yet.

### playerDirtyPosReset

```c
void playerDirtyPosReset(void);
```

No docblock yet.

### playerRespawn

```c
void playerRespawn(void);
```

No docblock yet.

### playerDeathMessage

```c
void playerDeathMessage(PlayerDie *player);
```

No docblock yet.

### playerDie

```c
void playerDie(PlayerDie *p, PlayerDieProp *killer, int param1, int param2, int param3, int param4, int param5);
```

No docblock yet.

### playerOnGroundDie

```c
void playerOnGroundDie(PlayerDie *p, int param1, int param2, int param3, int param4, int param5);
```

No docblock yet.

### playerMessage

```c
void playerMessage(PlayerWin *player, const unsigned char *message);
```

No docblock yet.

### playerAutoAimRestart

```c
void playerAutoAimRestart(void);
```

No docblock yet.

### playerAutoAimCalc

```c
void playerAutoAimCalc(float *a, float *dir, float *out);
```

No docblock yet.

### playerAutoAimTick

```c
void playerAutoAimTick(void);
```

No docblock yet.

### playerDeathView

```c
void playerDeathView(void);
```

No docblock yet.

---

## Related

- Uses: [PlayerLayout](PlayerLayout)
- Used By: none
- Related Blobs: none
