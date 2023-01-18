# Overview
Since game already provided lots of functions related to game entities, this section only added some that I think would be handy under some cases

# Functions
## `GetBodyJoints`
**Returns all joints connected to a body**
* Arguments:
```
handle: [number] handle of a body
```
* Return:
```
joints: [table] indexed table containing all joints connected to this body
```
* Example:
```lua
local body = FindBody("myBody")
local joints = GetBodyJoints(body) -- list of all joints connected

for i, joint in ipairs(joints) do
  ...
end
```

## `GetBodyLights`
**Returns all lights owned by a body**
* Arguments:
```
handle: [number] handle of a body
```
* Return:
```
lights: [table] indexed table containing all lights owned by this body
```
* Example:
```lua
local body = FindBody("myBody")
local lights = GetBodyLights(body) -- list of all lights in this body

for i, light in ipairs(lights) do
  ...
end
```

## `GetBodyVoxelCount`
**Returns number of voxels in a body, not including empty space**
* Arguments:
```
handle: [number] handle of a body
```
* Return:
```
count: [number] number of voxels in this body
```
* Example:
```lua
local body = FindBody("myBody")
local voxCount = GetBodyVoxelCount(body) -- number of voxels in this body
```

## `SetBodyCollisionFilter`
**Set all shapes inside a body to a given collision filter, similar to vanilla [`SetShapeCollisionFilter`](https://teardowngame.com/modding/api.html#SetShapeCollisionFilter)**
* Arguments:
```
handle: [number] handle of a body
```
* Return:
```
none
```
* Example:
```lua
SetBodyCollisionFilter(bodyA, 8, 8)
SetBodyCollisionFilter(bodyB, 8, 8)
-- Set all shapes in both bodies to layer 8 with mask 8
-- This would ignore collision of both bodies with rest of the world, but not between both of them
```

## `GetBodyHeading`
**Return current heading of a body**
* Arguments:
```
handle: [number] handle of a body
opt_vec: [table (vector)](optional) heading direction in body's local space, default forwards (-Z direction)
```
* Return:
```
heading: [table (vector)] heading of the direction in world space
```
* Eample:
```lua
local body = FindBody("myBody")
local heading = GetBodyHeading(body) -- heading of forward direction of body in world space 
```

## `GetTriggerRadius`
**Returns radius of a spherical trigger, in metres**
* Arguments:
```
handle: [number] handle of a spherical trigger
```
* Return
```
radius: [number] radius of trigger
```
* Example:
```lua
local trigger = FindTrigger("myTrigger")
local triggerR = GetTriggerRadius(trigger) -- radius of trigger in metres
```