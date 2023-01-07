# Overview
This section of library introduces Hex and RGB (0~255) support to vanilla game's draw and debug functions. This section also introduce several new functions to help with debugging (such as `DrawAxis`)

# Functions
## Debug Functions
### `DebugAxis`
**Draw a debug axis at a given transform, red for X, green for Y, blue for Z**
* Arguments:
```
trans: [table (transform)] transform of where the axis should be drawn at
opt_size: [number](optional) size of axis in metres, default 1
```
* Return:
```
none
```
* Example:
```lua
local bodyTrans = GetBodyTransform(body)
DebugAxis(bodyTrans, 0.5) -- draw debug axis with size of 0.5 at transform of body
```

### `DebugHexLine`
**Vanilla function `DebugLine` with Hex colour code support**
* Arguments:
```
pos0: [table (vector)] starting point of line
pos1: [table (vector)] end point of line
hexColor: [string] hex colour code for the line
opt_alpha: [number](optional) alpha of the line
```
* Return:
```
none
```

### `DebugRGBLine`
**Vanilla function `DebugLine` with RGB (0~255) colour code support**
* Arguments:
```
pos0: [table (vector)] starting point of line
pos1: [table (vector)] end point of line
RGBcolor: [table] table containing r, g, b channel values, indexed numerically from 1 to 3
opt_alpha: [number](optional) alpha of the line
```
* Return:
```
none
```

### `DebugHexCross`
**Vanilla function `DebugCross` with Hex colour code support**
* Arguments:
```
pos0: [table (vector)] position of cross
hexColor: [string] hex colour code for the line
opt_alpha: [number](optional) alpha of the line
```
* Return:
```
none
```

### `DebugRGBCross`
**Vanilla function `DebugCross` with RGB (0~255) colour code support**
* Arguments:
```
pos0: [table (vector)] position of cross
RGBcolor: [table] table containing r, g, b channel values, indexed numerically from 1 to 3
opt_alpha: [number](optional) alpha of the line
```
* Return:
```
none
```