*This section needs further documentation improvements to make it easier to understand*
# Overview
After Teardown game introduced object spawning in version 0.9.3, we can easily create a script which automatically spawns objects under certain conditions. This brings me the idea to automatically import mod data using spawn functions.

The first attempt on this was achieved successfully on my [YLVF](https://steamcommunity.com/sharedfiles/filedetails/?id=2414735882) mod, which allows players to subscribe to different vehicle packs and select them in a primary panel.

Pack operation functions in this library are more related to general usage therefore only basic functions are provided. However that's still powerful enough to introduce fantastic features.

# Concepts
Pack operations introduces two new concepts which would help you understand this section.

## Master
* A **Master** is a mod designed only for a specific group of matched packs. The master would automatically find all matched packs if master mod is enabled. The master can activate/inactivate any matched packs.

## Pack
* A **Pack** is a collection of extra contents designed only for a specific master mod. The pack would contain a script or a group of scripts which would execute and determine behaviour of this pack when pack is activated by master mod. The pack can neither activate itself automatically nor activated by other mods or player operations. Contents inside this pack would not be presented in game if not activated.

* Example: Pack A is designed for mod B, C is another mod. Both mod using pack operations but different setups
  1. Player doesn't have A but have B enabled: contents inside A are not available, inside B are available
  2. Player have A but doesn't have B enabled: contents inside A and B are unavailable
  3. Player have A and have enabled B: contents inside A and B are available
  4. Player have A and have enabled C: contents inside A are not available, inside C are available

# Operation Logic
This section only discuss the case when master mod is enabled

## Import & Initialize
1. Master searches for matched packs
2. If found, master would import this pack using `Spawn()` function
3. After found all packs, master returns the number of packs imported (0 if no pack found)
4. Master initialize registries for itself
5. Imported packs check if they're unique
6. If unique, each pack initialize registries for itself and returns its unique index
7. Initialization process finished

## Interaction
* Master activated by external conditions (e.g. player clicks on button)
* Master activate a selected pack and inactive itself (selection logic is customizable)
* Activated pack can choose to terminate directly, or activate master and terminate

# Functions
## `ImportPacks`
**Import packs according to given target file name and category**
* Arguments:
```
registry: [string] desired main parent registry node for packs, all related pack data would appear under this node
fileName: [string] prefab file containing pack execution script, path relative to its mod's own folder
category: [string] category appeared in spawn menu
```
* Return:
```
packNum: [number] number of packs imported, 0 if no pack found
```
* Example:

consider this setup:
  * pack's main mod folder
  * `spawn.txt`
```
myPackMod
⌊ spawn.txt
⌊ data
  ⌊ ...
⌊ PackImport
  ⌊ packImport.xml
  ⌊ packScript.lua
  ⌊ packData.lua
  ⌊ ...
⌊ ...
```
```
MOD/PackImport/packImport.xml : Pack for a mod/DUMMY
```
Where `packImport.xml` is the prefab containing pack's script

To make a mod to be able to import this pack, `fileName` should be `MOD/PackImport/packImport.xml`, `category` should be `Pack for a mod`.
`registry` can be freely chose (such as `level.modPacks`), however this registry **MUST** be accessible by other mods.

Therefore in your master mod:
```lua
function init() -- import process is suggested to be done in init()
  totalPacks = ImportPacks("level.modPacks", "MOD/PackImport/packImport.xml", "Pack for a mod")
  ...
end
```

## `InitPackRegistry`
**Initiallize each pack's registry node and status, this function MUST be called in pack script**
* Arguments:
```
registry: [string] desired main parent registry node for packs, all related pack data would appear under this node
useDesc: [boolean] true: set description of this pack to registry, default false
```
* Return:
```
unique: [boolean] identify whether this pack script is unique or not, to prevent accidentally duplicated script
ready: [boolean] identify whether this pack script is ready or not, to prevent script to execute before initialized
index: [number] assigned index of this pack in registry
```

## `GetMasterStatus`
**Get master's current status**
* Arguments:
```
registry: [string] desired main parent registry node for packs, all related pack data would appear under this node
```
* Return:
```
status: [boolean] master status, true for activated
```

## `GetPackStatus`
**Get a pack's current status**
* Arguments:
```
registry: [string] desired main parent registry node for packs, all related pack data would appear under this node
index: [number] assigned index of this pack in registry
```
* Return:
```
status: [boolean] pack status, true for activated
```

## `GetPackName`
**Get a pack's name**
* Arguments:
```
registry: [string] desired main parent registry node for packs, all related pack data would appear under this node
index: [number] assigned index of this pack in registry
```
* Return:
```
name: [string] name of this pack
```

## `GetPackDescription`
**Get a pack's description**
* Arguments:
```
registry: [string] desired main parent registry node for packs, all related pack data would appear under this node
index: [number] assigned index of this pack in registry
```
* Return:
```
desc: [string] description of this pack
```

## `Activatemaster`
**Activate master, this would automatically set all packs' status to false**
* Arguments:
```
registry: [string] desired main parent registry node for packs, all related pack data would appear under this node
```
* Return:
```
none
```

## `Activatepack`
**Activate a pack with given index in registry, this would automatically set master status to false**
* Arguments:
```
registry: [string] desired main parent registry node for packs, all related pack data would appear under this node
index: [number] assigned index of this pack in registry
```
* Return:
```
none
```

## `PackQuitAll`
**Set master and all packs' status to inactivated**
* Arguments:
```
registry: [string] desired main parent registry node for packs, all related pack data would appear under this node
```
* Return:
```
none
```