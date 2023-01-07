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
joints [table] indexed table containing all joints connected to this body
```
* Example:
```lua
local body = FindBody("myBody")
local joints = GetBodyJoints(body) -- list of all joints connected

for i, joint in ipairs(joints) do
  ...
end
```

## `GetBodyHeading`
**Return current heading of a body**
* Arguments:
```
handle: [number] handle of a body
opt_vec: [table (vector)](optional) heading direction in body's local space, default front (-Z direction)
```
* Return:
```
heading: [table (vector)] heading of the direction in world space
```
* Eample:
```lua
local body = FindBody("myBody")
local heading = GetBodyHeading(body) -- heading of front direction of body in world space 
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