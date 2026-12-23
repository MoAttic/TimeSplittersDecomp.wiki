<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Car) | [Up](Home) | [Next](Special)

# Prop

Source: `src/prop/prop.c`

## Data

### struct PropOverride

```c
struct PropOverride
```

No docblock yet.

### struct WallMem

```c
struct WallMem
```

No docblock yet.

### struct PropOrigBounds

```c
struct PropOrigBounds
```

No docblock yet.

### struct PropFloor

```c
struct PropFloor
```

No docblock yet.

### struct RTRemote

```c
struct RTRemote
```

No docblock yet.

### struct DropTeamNames

```c
struct DropTeamNames
```

No docblock yet.

### struct DropTeamText

```c
struct DropTeamText
```

No docblock yet.

### struct HeadMtx

```c
struct HeadMtx
```

No docblock yet.

### struct HeadTickData

```c
struct HeadTickData
```

No docblock yet.

### struct DropPadProp

```c
struct DropPadProp
```

No docblock yet.

### struct PropWindow

```c
struct PropWindow
```

No docblock yet.

### struct PdTeam

```c
struct PdTeam
```

No docblock yet.

## Functions

### propControlPanelActivated

```c
int propControlPanelActivated(void);
```

No docblock yet.

### propRestartWallMem

```c
void propRestartWallMem(void);
```

No docblock yet.

### propResetWallMem

```c
void propResetWallMem(void);
```

No docblock yet.

### propAllocWallMem

```c
void *propAllocWallMem(int size);
```

No docblock yet.

### propGetOriginalWalls

```c
void propGetOriginalWalls(int propNum, PropWall ***walls, int **parts);
```

No docblock yet.

### propGetOriginalFloors

```c
void propGetOriginalFloors(int propNum, PropFloor ***floors, int **parts);
```

No docblock yet.

### propDump

```c
void propDump(const Prop *props, int count);
```

No docblock yet.

### propRestart

```c
void propRestart(void);
```

No docblock yet.

### propReset

```c
void propReset(void);
```

No docblock yet.

### propEnd

```c
void propEnd(void);
```

No docblock yet.

### propGetName

```c
char *propGetName(int type);
```

No docblock yet.

### propSetOb

```c
void propSetOb(int type, void *ob);
```

No docblock yet.

### propSetHandler

```c
void propSetHandler(Prop *p, int idx, void *fn, void *data);
```

No docblock yet.

### getPropType

```c
int getPropType(int type);
```

No docblock yet.

### propAddPreLoad

```c
void propAddPreLoad(int type);
```

No docblock yet.

### propGetAimProp

```c
Prop *propGetAimProp(void);
```

No docblock yet.

### propCalculateWalls

```c
void propCalculateWalls(Prop *p, int animated);
```

No docblock yet.

### propCalculateFloors

```c
void propCalculateFloors(Prop *p, int animated);
```

No docblock yet.

### propCalculateWallsFloorsOriginal

```c
void propCalculateWallsFloorsOriginal(int type, int id);
```

No docblock yet.

### propCalculateCentrePos

```c
void propCalculateCentrePos(Prop *p);
```

No docblock yet.

### propAllocateWallsFloors

```c
void propAllocateWallsFloors(Prop *p);
```

No docblock yet.

### propNeedsWallsFloorsCalculating

```c
int propNeedsWallsFloorsCalculating(int type);
```

No docblock yet.

### propNeedsBoundsCalculating

```c
int propNeedsBoundsCalculating(int type);
```

No docblock yet.

### propDoCollisionsCanNotPush

```c
int propDoCollisionsCanNotPush(int type);
```

No docblock yet.

### propDoCollisionsCanPush

```c
int propDoCollisionsCanPush(int type);
```

No docblock yet.

### propPutPropInCollisionList

```c
void propPutPropInCollisionList(Prop *p);
```

No docblock yet.

### getfreehead

```c
PropHead *getfreehead(void);
```

No docblock yet.

### freehead

```c
void freehead(PropHead *head);
```

No docblock yet.

### propNew

```c
Prop *propNew(int propId, float xArg, float yArg, float zArg, float yaw);
```

No docblock yet.

### initDamagedProps

```c
void initDamagedProps(Prop *p);
```

No docblock yet.

### getPropViewportDrawFlags

```c
int getPropViewportDrawFlags(void);
```

No docblock yet.

### WritePropKeyFile

```c
void WritePropKeyFile(void);
```

No docblock yet.

### propEditSave

```c
void propEditSave(void);
```

No docblock yet.

### propGetNewExtref

```c
int propGetNewExtref(void);
```

No docblock yet.

### propDelete

```c
void propDelete(Prop *p);
```

No docblock yet.

### propRemovePropFromCollisionList

```c
void propRemovePropFromCollisionList(Prop *p);
```

No docblock yet.

### remoteGetPivoteOffset

```c
int remoteGetPivoteOffset(Prop *p);
```

No docblock yet.

### remoteGetPivotePos

```c
void remoteGetPivotePos(Prop *p, float *result);
```

No docblock yet.

### remotePropNew

```c
Prop *remotePropNew(int id, float *positionArg, float yaw, float *originArg, int flagsArg, float range, float yawMinArg, float yawMax, float angle, float velocity, int ownerArg, int teamArg);
```

No docblock yet.

### doorNewInVolume

```c
Prop *doorNewInVolume(int id, int volumeId, int direction);
```

No docblock yet.

### doorActivate

```c
void doorActivate(Prop *p);
```

No docblock yet.

### doorNew

```c
Prop *doorNew(int id, float x, float y, float z, int index);
```

No docblock yet.

### gunNew

```c
Prop *gunNew(int id, float x, float y, float z, float yaw);
```

No docblock yet.

### propCalcRooms

```c
void propCalcRooms(Prop *p);
```

No docblock yet.

### propSetRoom

```c
void propSetRoom(Prop *p);
```

No docblock yet.

### propUpdate

```c
void propUpdate(Prop *p);
```

No docblock yet.

### propUpdateRooms

```c
void propUpdateRooms(void);
```

No docblock yet.

### propChrCanPickupBag

```c
int propChrCanPickupBag(BagChr *chr, BagProp *bag);
```

No docblock yet.

### lobsterPropTick

```c
void lobsterPropTick(Prop *p);
```

No docblock yet.

### pickupPropTick

```c
void pickupPropTick(Prop *p);
```

No docblock yet.

### propDropBagOnDrop

```c
void propDropBagOnDrop(void *character, void *pad, Prop *p);
```

No docblock yet.

### bagSecuredMessage

```c
void bagSecuredMessage(BagChr *character);
```

No docblock yet.

### headPropNew

```c
Prop *headPropNew(Prop *source, float *velocity);
```

No docblock yet.

### headPropTick

```c
void headPropTick(Prop *p);
```

No docblock yet.

### doorPropTick

```c
void doorPropTick(Prop *p);
```

No docblock yet.

### doorLock

```c
void doorLock(int idx);
```

No docblock yet.

### doorUnlock

```c
void doorUnlock(int idx);
```

No docblock yet.

### doorOpen

```c
void doorOpen(int idx);
```

No docblock yet.

### doorClose

```c
void doorClose(int idx);
```

No docblock yet.

### remoteGetStandPos

```c
void remoteGetStandPos(Prop *p, float yaw, float *position);
```

No docblock yet.

### remoteGetStandAngle

```c
float remoteGetStandAngle(Prop *p, const float *position);
```

No docblock yet.

### remotePropTick

```c
void remotePropTick(Prop *p);
```

No docblock yet.

### chrPropTick

```c
void chrPropTick(Prop *p);
```

No docblock yet.

### chrPropTickAfter

```c
void chrPropTickAfter(Prop *p);
```

No docblock yet.

### corpsePropTick

```c
void corpsePropTick(Prop *p);
```

No docblock yet.

### gunPropTick

```c
void gunPropTick(void);
```

No docblock yet.

### droppingPickupPropTick

```c
void droppingPickupPropTick(Prop *p);
```

No docblock yet.

### propDrop

```c
void propDrop(Prop *p, PdChr *chrArg, int *thrown);
```

No docblock yet.

### propUnattach

```c
void propUnattach(Prop *p);
```

No docblock yet.

### propTickBefore

```c
void propTickBefore(void);
```

No docblock yet.

### propUpdateObjectLighting

```c
static __inline__ void propUpdateObjectLighting(Prop *p, int attached);
```

No docblock yet.

### propTickAfter

```c
void propTickAfter(void);
```

No docblock yet.

### propTickPlayer

```c
void propTickPlayer(void);
```

No docblock yet.

### propGfxRoomPreproc

```c
void propGfxRoomPreproc(void);
```

No docblock yet.

### propGfxRoom

```c
void propGfxRoom(int room, int renderPass);
```

No docblock yet.

### propAttachUpdate

```c
void propAttachUpdate(Prop *p);
```

No docblock yet.

### propSetAttached

```c
void propSetAttached(Prop *p, Prop *parent, int param2, int param3);
```

No docblock yet.

### propSetMtxRoll

```c
void propSetMtxRoll(Prop *p, PropOb *ob, const float pos[3], float roll, float yaw);
```

No docblock yet.

### propGetNext

```c
Prop *propGetNext(Prop *p, int type);
```

No docblock yet.

### propGetNum

```c
Prop *propGetNum(int id);
```

No docblock yet.

### propLineTestRoom

```c
Prop *propLineTestRoom(int room, float *start, float *dir, int mode, float *outPos, float *outNormal, int mask, int flags);
```

No docblock yet.

### MoveTestPropWalls

```c
float MoveTestPropWalls(int param0, Prop *p, float *box, float *pos, float radius, float height, float *dir, float *normal, float *out);
```

No docblock yet.

### propMoveTestRoom

```c
int propMoveTestRoom(int chrnum, int room, float *box, float *pos, float radius, float height, float *dir, float *outFrac, float *outNormal, float *outRadius, float *outRadiusNormal, int canPush);
```

No docblock yet.

### propFindFloorHeightRoom

```c
float propFindFloorHeightRoom(int room, float *position, int *flags, void **floorProp);
```

No docblock yet.

### propSwipeTest

```c
int propSwipeTest(Prop *p, float *pos, float *a, float *b, float *hitPos, float *hitNormal);
```

No docblock yet.

### propDamage

```c
void propDamage(Prop *p, float damage, Prop *source, const float *pos, int type, int hitType, const float *hitDir, int extra, int flags);
```

No docblock yet.

---

## Related

- Uses: [PropLayout](PropLayout)
- Used By: none
- Related Blobs: none
