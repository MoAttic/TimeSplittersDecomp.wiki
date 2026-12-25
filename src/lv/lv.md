<!-- cakeunbake:generated, do not edit by hand -->

[Prev](../joy/joy.md) | [Up](../../Home.md) | [Next](lvsetup.md)

# lv

Source: `src/lv/lv.c`

## Data

### struct LvInfo

```c
struct LvInfo
```

One entry of the level table `lvinfo`.

Behavior:

- Pairs a level number with its name and presentation settings.

Invariants:

- The table ends at an entry without a name.

## Functions

### lvGetNumFromName

```c
int lvGetNumFromName(const char *name);
```

Turns a level name from the command line or menus into its level id.

Behavior:

- Compares the name, ignoring case, with the level table names, localised outside US 1.1.

Parameters:

- `name`: level name or decimal number.

Returns: the level id, or `atoi(name)` when no name matches.

### lvGetNameFromNum

```c
const char *lvGetNameFromNum(int level);
```

Gives the display name of a level.

Behavior:

- Searches the level table. Outside US 1.1 the name is taken in the current language.

Parameters:

- `level`: level id.

Returns: the name, or null when the id is not listed.

### lvGetTuneNum

```c
int lvGetTuneNum(void);
```

Chooses the music track of the current level.

Behavior:

- Reads the level table, or the loaded map file on level 100.

Returns: track number, or 0 for no music.

Note: The `-snd` switch returns 0. A map file's explicit track (MapHeader tune) wins over the default of its tileset 0 to 4.

### lvGetSkyPropNum

```c
int lvGetSkyPropNum(void);
```

Gives the sky prop of the current level.

Behavior:

- Reads the level table.

Returns: sky prop id, or -1 when the level has none or is not listed.

---

## Related

- Uses: [chr_layout](../../include/chr_layout.md), [enemy_layout](../../include/enemy_layout.md), [lv_layout](../../include/lv_layout.md), [mm_files](../../include/mm_files.md), [mm_main_layout](../../include/mm_main_layout.md), [player_layout](../../include/player_layout.md), [preload_layout](../../include/preload_layout.md), [prop_layout](../../include/prop_layout.md)
- Used By: none
- Related Blobs: none
