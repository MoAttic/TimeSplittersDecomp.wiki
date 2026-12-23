<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Special) | [Up](Home) | [Next](Music)

# Propsetup

Source: `src/propsetup/propsetup.c`

## Data

### struct Prop

```c
struct Prop
```

No docblock yet.

### struct PropData

```c
struct PropData
```

No docblock yet.

### struct PropType

```c
struct PropType
```

No docblock yet.

### struct Player

```c
struct Player
```

No docblock yet.

## Functions

### propFileInName

```c
char *propFileInName(void);
```

Builds the prop setup file name of the current level.

Returns: The shared name buffer.

### propEditable

```c
int propEditable(void);
```

Tells whether props may be edited.

Returns: Always 1.

### propEditValidPropnum

```c
static int propEditValidPropnum(int n);
```

Tells whether a prop number may be placed by the editor. Only prop types 1 and 8 qualify.

Parameters:

- `n`: Prop table index.

Returns: Nonzero when valid.

### propEditDelete

```c
static void propEditDelete(Prop *prop);
```

Deletes a prop from the world.

Parameters:

- `prop`: Prop to delete.

### propEditCreate

```c
static Prop *propEditCreate(int num, int extref);
```

Creates a prop at the aim point of the current player.

Parameters:

- `num`: Prop table index.
- `extref`: External reference value for the new prop.

Returns: The new prop.

### propEditMove

```c
void propEditMove(Prop *prop);
```

Moves the held prop to the aim position of the current player.

Parameters:

- `prop`: Prop being moved.

### propEditChange

```c
void propEditChange(Prop *prop, int dir);
```

Steps a prop to the next valid prop number in a direction. Wraps at both ends of the table, whose last index is 713.

Parameters:

- `prop`: Prop being changed.
- `dir`: Step of 1 or -1.

### propEditGfx

```c
void propEditGfx(void);
```

Draws the prop editor display. Does nothing.

---

## Related

- Uses: none
- Used By: none
- Related Blobs: none
