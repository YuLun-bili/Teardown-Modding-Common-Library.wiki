# Overview
Game API have provided a lot of functions related to vectors, quaternions and transforms, this library only added some which could be helpful under certain cases

# Functions
## `VecAlignXZ`
**Create a vector represents Y direction according to two non parallel vectors**
* Arguments:
```
vec0: [table (vector)] first vector
vec1: [table (vector)] second vector
```
* Return:
```
vec: [table (vector)] vector represents Y direction (perpendicular to both vector given)
```
* Example:
```lua
local vecX = Vec(9, 0.2, -5)
local vecZ = Vec(5.3, -16, -0.55)
local vecY = VecAlignXZ(vecX, vexZ) -- vecY is perpendicular to vecX and vecZ
```

## `TransformToLocalQuat`
**Transform a quaternion into local space of the parent transform. This is the opposite of `TransformToParentQuat()`**
* Arguments:
```
trans: [table (transform)] parent transform
quat: [table (quaternion)] quaternion
```
* Return:
```
locQuat: [table (quaternion)] quaternion in local space
```
* Example:
```lua
local quatWorld = QuatEuler(25, 70, 0)
local trans = GetBodyTransform(body)
local quatBody = TransformToLocalQuat(trans, quatWorld)
```

## `TransformToParentQuat`
**Transform a quaternion out of local space of the parent transform. This is the opposite of `TransformToLocalQuat()`**
* Arguments:
```
trans: [table (transform)] parent transform
quat: [table (quaternion)] quaternion
```
* Return:
```
locQuat: [table (quaternion)] quaternion in world space
```
* Example:
```lua
local quatBody = QuatEuler(25, 70, 0)
local trans = GetBodyTransform(body)
local quatWorld = TransformToParentQuat(trans, quatBody)
```

## `FormatAabb`
**Generate two vector which would represent staring (minimum) and ending (maximum) point of an aabb separately according to two given points**
* Arguments:
```
point1: [table (vector)] a point representing one vertex of aabb
point2: [table (vector)] another point representing opposite vertex of aabb
```
* Return:
```
min: [table (vector)] starting(minimum) point of aabb
max: [table (vector)] ending(maximum) point of aabb
```
* Example:
```lua
local pointA, pointB = {...}, {...}
-- two world space points
-- however we only know they always be two opposite vertexs but not always being minimum or maximum of aabb (such as due to rotation of object)
local min, max = FormatAabb(pointA, pointB)
-- now min and max would be minimum or maximum point of aabb
```

## `IsPointInAabb`
**Checks if a point is within range of an aabb**
* Arguments:
```
point: [table (vector)] checking point vector
min: [table (vector)] minimum point of aabb
max: [table (vector)] maximum point of aabb
```
* Return:
```
inside: [bool] true if point is inside aabb
```
* Example:
```lua
local point = {...} -- an arbitrary point
local min, max = GetBodyBounds(body)
if IsPointInAabb(point, min, max) then
  ...
  -- only executs when point is inside body's aabb bound
end
```

## `IsAabbOverlapping`
**Checks if two aabb box are overlapping**
* Arguments:
```
min1: [table (vector)] minimum point of one aabb
max1: [table (vector)] maximum point of one aabb
min2: [table (vector)] minimum point of another aabb
max2: [table (vector)] maximum point of another aabb
```
* Return:
```
overlap: [bool] true if aabbs are overlapping
```
* Example:
```lua
local min1, max1 = GetBodyBounds(body1)
local min2, max2 = GetBodyBounds(body2)
if IsAabbOverlapping(min1, max1, min2, max2) then
  ...
  -- only executs when tow body's aabbs are overlapping
end
```