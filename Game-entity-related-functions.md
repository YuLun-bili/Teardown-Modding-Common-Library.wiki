# Overview
Since game already provided lots of functions related to game entities, this section only added some that I think would be handy under some cases

# Shape Functions
## `GetShapeCentre`
**Returns geometric centre of a shape in world space**
* Arguments:
```
handle: [number] handle of a shape
```
* Return:
```
centre: [table (vector)] vector of geometric centre of shape in world space
```
* Eample:
```lua
local shape = FindShape("shape")
local centrePos = GetBodyHeading(shape) -- geometric centre of shape
```
# Body Functions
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
**Returns current heading of a body**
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

## `GetBodyCentre`
**Returns geometric centre of a body**
* Arguments:
```
handle: [number] handle of a body
```
* Return:
```
centre: [table (vector)] vector of geometric centre of body
```
* Eample:
```lua
local body = FindBody("myBody")
local centrePos = GetBodyHeading(body) -- geometric centre of body
```

## `IsBodyTouching`
**Returns ture if two bodies have physical overlap otherwise false**
* Arguments:
```
handle1: [number] handle of one body
handle2: [number] handle of another body
```
* Return:
```
touching: [bool] whether or not bodies have physical overlap
```
* Eample:
```lua
local body1 = FindBody("myBody1")
local body2 = FindBody("myBody2")
if IsBodyTouching(body1, body2) then
  ...
  -- only executes when two bodies are touching
end
```
# Trigger Functions
## `GetTriggerRadius`
**Returns radius of a spherical trigger, in metres**
* Arguments:
```
handle: [number] handle of a spherical trigger
```
* Return:
```
radius: [number] radius of trigger
```
* Example:
```lua
local trigger = FindTrigger("myTrigger")
local triggerR = GetTriggerRadius(trigger) -- radius of trigger in metres
```
# Fire Functions
## `LocateFire`
**Returns an indexed table of *fire data*. *Fire data* is a table consists of a vector and a number (fire count). Vectors are locations of center of *cells* (AABB boxes) those have at least 1 fire inside. Fires have to be within a given range and each *cells'* size are under a given value.**


**⚠️This function could never return exact locations of fires.**

* Arguments:
```
center: [table (vector)] center of fire checking AABB box
radius_pow: [number] radius of AABB box.*¹
accuracy_pow: [number] radius of AABB cell.*²
```
⚠️Notice
1. Radius is given as [`⌊log₂ r⌋`](https://en.wikipedia.org/wiki/List_of_mathematical_symbols_by_subject#Elementary_functions), where r is radius of inscribed sphere of AABB box in metres
2. Radius is given as [`⌊log₂ r⌋`](https://en.wikipedia.org/wiki/List_of_mathematical_symbols_by_subject#Elementary_functions), where r is radius of inscribed sphere of each cell in metres
* Return:
```
fireData: [table] indexed table containing fire data
```
Structure of *fire data* is as follow
```lua
fireData = {
    {pos = {14, 5, 2}, count = 2},
    {pos = {11, 45, 14}, count = 1},
    {pos = {-3, 2, 33}, count = 3}
}
```
* Example:
```lua
local fireList = LocateFire(Vec(0, 4, 0), 2, -1)
-- locate fires within AABB box which center at (0, 4, 0) with radius of 2^2=4, each cell with radius 2^-1=0.5
for i, fire in ipairs(fireList) do
    if fire.count > 5 then
        RemoveAabbFires(VecAdd(fire.pos, Vec(-0.5, -0.5, -0.5)), VecAdd(fire.pos, Vec(0.5, 0.5, 0.5)))
    end
end
```
# Vehicle Functions
## `GetVehicleBodies`
**Returns all bodies owned by a vehicle, including wheel bodies**
* Arguments:
```
handle: [number] handle of a vehicle
```
* Return:
```
bodies: [table] indexed table of all bodies owned by this vehicle
```
* Example:
```lua
local vehi = FindVehicle("myVehicle", true)
local vehiBody = GetVehicleBody(vehi)
-- main body of vehicle vehi, this is a vanilla API function
local vehiBodies = GetVehicleBodies(vehi)
-- all bodies owned by vehicle vehi
```
## `GetVehicleWheelBodies`
**Returns all wheel bodies of a vehicle**

**⚠️This function DOES NOT return wheel entities**
* Arguments:
```
handle: [number] handle of a vehicle
```
* Return:
```
bodies: [table] indexed table of all wheel bodies owned by this vehicle
```
* Example:
```lua
local vehi = FindVehicle("myVehicle", true)
local wheelBodies = GetVehicleWheelBodies(vehi)
for i, wheel in ipairs(wheelBodies) do
    DrawBodyOutline(wheel, 1) -- outline wheels
end
```
## `GetVehicleWheelShapes`
**Returns all wheel shapes of a vehicle**

**⚠️This function DOES NOT return wheel entities**
* Arguments:
```
handle: [number] handle of a vehicle
```
* Return:
```
bodies: [table] indexed table of all wheel shapes owned by this vehicle
```
* Example:
```lua
local vehi = FindVehicle("myVehicle", true)
local wheelShapes = GetVehicleWheelBodies(vehi)
for i, wheel in ipairs(wheelShapes) do
    DrawShapeOutline(wheel, 1) -- outline wheel shapes
end
```