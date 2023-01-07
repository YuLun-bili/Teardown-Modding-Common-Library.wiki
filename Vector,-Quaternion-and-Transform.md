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
**Transform a quaternion into local space out of the parent transform. This is the opposite of `TransformToParentQuat()`**
* Arguments:
```
trans: [table (transform)] parent transform
quat: [table (quaternion)] quaternion
```