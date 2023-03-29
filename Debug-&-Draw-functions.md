# Overview
This section of library introduces Hex and RGB (0~255) support to vanilla game's draw and debug functions. This section also introduce several new functions to help with debugging (such as `DrawAxis`)

# Functions (Debug Functions)

## `DebugAxis`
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

## `DebugHexLine`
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

## `DebugRGBLine`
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

## `DebugHexCross`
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

## `DebugRGBCross`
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

## `DebugAabb`
**Draw a debug aabb with given start and end points**
* Arguments:
```
start: [table (vector)] staring point of aabb in world space
end: [table (vector)] end point of aabb in world space
opt_r: [number](optional) red channel value of aabb, range 0~1
opt_g: [number](optional) green channel value of aabb, range 0~1
opt_b: [number](optional) blue channel value of aabb, range 0~1
opt_alpha: [number](optional) alpha channel value of aabb, range 0~1
```
* Return:
```
none
```
* Example:
```lua
local minPos, maxPos = GetBodyBounds(body)
DebugAabb(minPos, maxPos, 1, 0.5, 0) -- draw debug aabb of body bound in orange ({255, 127.5, 0})
```

## `DebugHexAabb`
**`DebugAabb` function with Hex colour code support**
* Arguments:
```
start: [table (vector)] staring point of aabb in world space
end: [table (vector)] end point of aabb in world space
hexColor: [string] hex colour code for box
opt_alpha: [number](optional) alpha channel value of aabb, range 0~1
```
* Return:
```
none
```

## `DebugRGBAabb`
**`DebugAabb` function with RGB (0~255) colour code support**
* Arguments:
```
start: [table (vector)] staring point of aabb in world space
end: [table (vector)] end point of aabb in world space
RGBcolor: [table] table containing r, g, b channel values, indexed numerically from 1 to 3
opt_alpha: [number](optional) alpha channel value of aabb, range 0~1
```
* Return:
```
none
```

# Functions (Draw Functions)
## `DrawAxis`
**Draw an axis at a given transform, red for X, green for Y, blue for Z**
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
DrawAxis(bodyTrans, 0.5) -- draw axis with size of 0.5 at transform of body
```

## `DrawHexLine`
**Vanilla function `DrawLine` with Hex colour code support**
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

## `DrawRGBLine`
**Vanilla function `DrawLine` with RGB (0~255) colour code support**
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

## `DrawShapeHexOutline`
**Vanilla function `DrawShapeOutline` with Hex colour code support**
* Arguments:
```
handle: [number] handle of a shape
hexColor: [string] hex colour code for outline
opt_alpha: [number](optional) alpha of outline
```
* Return:
```
none
```

## `DrawShapeRGBOutline`
**Vanilla function `DrawShapeOutline` with RGB (0~255) colour code support**
* Arguments:
```
handle: [number] handle of a shape
RGBcolor: [table] table containing r, g, b channel values, indexed numerically from 1 to 3
opt_alpha: [number](optional) alpha of outline
```
* Return:
```
none
```

## `DrawBodyHexOutline`
**Vanilla function `DrawBodyOutline` with Hex colour code support**
* Arguments:
```
handle: [number] handle of a body
hexColor: [string] hex colour code for outline
opt_alpha: [number](optional) alpha of outline
```
* Return:
```
none
```

## `DrawBodyRGBOutline`
**Vanilla function `DrawBodyOutline` with RGB (0~255) colour code support**
* Arguments:
```
handle: [number] handle of a body
RGBcolor: [table] table containing r, g, b channel values, indexed numerically from 1 to 3
opt_alpha: [number](optional) alpha of outline
```
* Return:
```
none
```

## `DrawHexSprite`
**Vanilla function `DrawSprite` with Hex colour code support**
* Arguments:
```
handle: [number] handle of a sprite
trans: [table (transform)] transform of the sprite in world space
width: [number] width of sprite in metres
height: [number] height of sprite in metres
hexColor: [string] hex colour code for the sprite
opt_alpha: [number](optional) alpha of the sprite
opt_depthTest: [boolean](optional) whether or not enable depth test, default false
opt_additve: [boolean](optional) whether or not additive blending, default false
```
* Return:
```
none
```

## `DrawRGBSprite`
**Vanilla function `DrawSprite` with RGB (0~255) colour code support**
* Arguments:
```
handle: [number] handle of a sprite
trans: [table (transform)] transform of the sprite in world space
width: [number] width of sprite in metres
height: [number] height of sprite in metres
RGBcolor: [table] table containing r, g, b channel values, indexed numerically from 1 to 3
opt_alpha: [number](optional) alpha of the sprite
opt_depthTest: [boolean](optional) whether or not enable depth test, default false
opt_additve: [boolean](optional) whether or not additive blending, default false
```
* Return:
```
none
```

## `DrawAabb`
**Draw an aabb with given start and end points**
* Arguments:
```
start: [table (vector)] staring point of aabb in world space
end: [table (vector)] end point of aabb in world space
opt_r: [number](optional) red channel value of aabb, range 0~1
opt_g: [number](optional) green channel value of aabb, range 0~1
opt_b: [number](optional) blue channel value of aabb, range 0~1
opt_alpha: [number](optional) alpha channel value of aabb, range 0~1
```
* Return:
```
none
```
* Example:
```lua
local minPos, maxPos = GetBodyBounds(body)
DrawAabb(minPos, maxPos, 1, 0.5, 0) -- draw aabb of body bound in orange ({255, 127.5, 0})
```

## `DrawHexAabb`
**`DrawAabb` function with Hex colour code support**
* Arguments:
```
start: [table (vector)] staring point of aabb in world space
end: [table (vector)] end point of aabb in world space
hexColor: [string] hex colour code for box
opt_alpha: [number](optional) alpha channel value of aabb, range 0~1
```
* Return:
```
none
```

## `DrawRGBAabb`
**`DrawAabb` function with RGB (0~255) colour code support**
* Arguments:
```
start: [table (vector)] staring point of aabb in world space
end: [table (vector)] end point of aabb in world space
RGBcolor: [table] table containing r, g, b channel values, indexed numerically from 1 to 3
opt_alpha: [number](optional) alpha channel value of aabb, range 0~1
```
* Return:
```
none
```