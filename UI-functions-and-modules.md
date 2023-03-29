# Overview
This library introduces Hex and RGB (0~255) support towards all vanilla UI functions. This library also added several UI modules which can be handy in some cases

# Functions
## `UiHexColor`
**Vanilla function `UiColor` with Hex colour code support**
* Arguments:
```
hexColor: [string] hex colour code
opt_alpha: [number](optional) alpha value, default 1
```
* Return:
```
none
```

## `UiRGBColor`
**Vanilla function `UiColor` with RGB (0~255) colour code support**
* Arguments:
```
RGBcolor: [table] table containing r, g, b channel values, indexed numerically from 1 to 3
opt_alpha: [number](optional) alpha value, default 1
```
* Return:
```
none
```

## `UiAlphaFilter`
**Alpha filter, multiplied to all future UI elements in this scope. Equivalent to `UiColorFilter(1, 1, 1, alpha)`**
* Arguments:
```
alpha: [number] alpha filter value
```
* Return:
```
none
```

## `UiHexColorFilter`
**Vanilla function `UiColorFilter` with Hex colour code support**
* Arguments:
```
hexColor: [string] hex colour code
opt_alpha: [number](optional) alpha value, default 1
```
* Return
```
none
```

## `UiRGBColorFilter`
**Vanilla function `UiColorFilter` with RGB (0~255) colour code support**
* Arguments:
```
RGBcolor: [table] table containing r, g, b channel values, indexed numerically from 1 to 3
opt_alpha: [number](optional) alpha value, default 1
```
* Return
```
none
```

## `UiHexTextOutline`
**Vanilla function `UiTextoutline` with Hex colour code support**
* Arguments:
```
hexColor: [string] hex colour code
opt_alpha: [number](optional) alpha value, default 1
opt_thickness: [number] thickness of outline, default 0.1
```
* Return
```
none
```

## `UiRGBTextOutline`
**Vanilla function `UiTextoutline` with RGB (0~255) colour code support**
* Arguments:
```
RGBcolor: [table] table containing r, g, b channel values, indexed numerically from 1 to 3
opt_alpha: [number](optional) alpha value, default 1
opt_thickness: [number] thickness of outline, default 0.1
```
* Return
```
none
```

## `UiHexTextShadow`
**Vanilla function `UiTextShadow` with Hex colour code support**
* Arguments:
```
hexColor: [string] hex colour code
opt_alpha: [number](optional) alpha value, default 1
opt_distance: [number](optional) distance between shadow and text, default 1.0
opt_blur: [number](optional) shadow blur strength, default 0.5
```
* Return:
```
none
```

## `UiRGBTextShadow`
**Vanilla function `UiTextShadow` with RGB (0~255) colour code support**
* Arguments:
```
RGBcolor: [table] table containing r, g, b channel values, indexed numerically from 1 to 3
opt_alpha: [number](optional) alpha value, default 1
opt_distance: [number](optional) distance between shadow and text, default 1.0
opt_blur: [number](optional) shadow blur strength, default 0.5
```
* Return:
```
none
```

## `UiHexButtonImageBox`
**Vanilla function `UiButtonImageBox` with Hex colour code support**
* Arguments:
```
path: [string] path to image
borderWidth: [number] width of button border
borderheight: [number] height of button border
hexColor: [string] hex colour code
opt_alpha: [number](optional) alpha value, default 1
```
* Return:
```
none
```

## `UiRGBButtonImageBox`
**Vanilla function `UiButtonImageBox` with RGB (0~255) colour code support**
* Arguments:
```
path: [string] path to image
borderWidth: [number] width of button border
borderheight: [number] height of button border
RGBcolor: [table] table containing r, g, b channel values, indexed numerically from 1 to 3
opt_alpha: [number](optional) alpha value, default 1
```
* Return:
```
none
```

## `UiHexButtonHoverColor`
**Vanilla function `UiButtonHoverColor` with hex colour code support**
* Arguments:
```
hexColor: [string] hex colour code
opt_alpha: [number](optional) alpha value, default 1
```
* Return:
```
none
```

## `UiRGBButtonHoverColor`
**Vanilla function `UiButtonHoverColor` with RGB (0~255) colour code support**
* Arguments:
```
RGBcolor: [table] table containing r, g, b channel values, indexed numerically from 1 to 3
opt_alpha: [number](optional) alpha value, default 1
```
* Return:
```
none
```

## `UiHexButtonPressColor`
**Vanilla function `UiButtonPressColor` with hex colour code support**
* Arguments:
```
hexColor: [string] hex colour code
opt_alpha: [number](optional) alpha value, default 1
```
* Return:
```
none
```

## `UiRGBButtonPressColor`
**Vanilla function `UiButtonPressColor` with RGB (0~255) colour code support**
* Arguments:
```
RGBcolor: [table] table containing r, g, b channel values, indexed numerically from 1 to 3
opt_alpha: [number](optional) alpha value, default 1
```
* Return:
```
none
```

## `UiScaleShear`
**Apply shear transform to all UI elements after this function call until current state is poped by `UiPop`. ⚠️Notice: This function is not accurate and shear factor is NOT linear, only two anchor values are: 0 (no shear), 1 (shear angle at 45 degrees)**

This function is named as `UiScaleShear` for future compatibility in case when Teardown devs decided to add vanilla shear function (such as `UiShear`)
* Arguments:
```
direction: [string] direction of shearing, should be "x", "y", "-x", or "-y"
factor: [number] shear factor, should be non-negative.
⚠️Notice: factor is NOT linear, only two anchor values are: 0 (no shear), 1 (shear angle at 45 degrees)
```
* Return:
```
none
```
* Example:
```lua
UiScaleShear("x", 1)
UiFont("regular.ttf", 36)
UiText("sheared text")
```

# Modules
Modules are group of ui functions with some extra logic and/or layout that is ready to use in any scripts.

## `UiToggleTextButton`
**A button that toggles a variable and display texts corresponding to variable value**

A simple example is "On-Off Button". Toggles a variable and display "On" when `true` and "Off" when `false`.
* Arguments:
```
condition: [boolean] variable for determine button status
textList: [table] table containing texts would displayed at different status, indexed numerically from 1 to 2, 1 for true
width: [number] width of button
height: [number] height of button
```
* Return
```
press: [boolean] whether this button is being pressed
condition: [boolean] toggled input condition if pressed, or remains same
```
* Example
```lua
function init()
  ...
  cond = false -- a condition variable
  texts = {"On", "Off"} -- "On" when cond is true, otherwise "Off"
  ...
end

function draw()
  ...
  local pressed = false
  pressed, cond = UiToggleTextButton(cond, texts, 200, 30) -- toggle cond when pressed, also change text correspondingly
  ...
end
```

## `UiCycleTextButton`
**A button that increases a variable value by 1 every time it got pressed. When increased to max, value would drop back to 1. Texts would display correspondingly**

A simple application is a mode selection button, will cover this in Example
* Arguments:
```
cycle: [number] current status value, this value should be a positive integer
textList: [table] table containing texts would displayed at different status, indexed numerically from 1 to n, n is the max value for cycle
width: [number] width of button
height: [number] height of button
opt_decrease: [boolean] if true, would decrease by 1 when pressed, default false
```
* Return:
```
press: [boolean] whether this button is being pressed
cycle: [number] changed status value if pressed, or remains same
```
* Example: (increase)
```lua
function init()
  ...
  settingMode = 1 -- initial status
  modeText = {"default", "inverted", "enhanced", "disabled"} -- since we have 4 numerically indexed fields, max value is 4
  ...
end

function draw()
  ...
  local pressed = false
  pressed, settingMode = UiCycleTextButton(settingMode, modeText, 220, 28)
  -- The button would display "default" after initialized
  -- when player clicks on it, it would increase settingMode by 1 each time, text would change accordingly
  -- if player press again when settingMode is 4, theoretically it should be 5, but 5 > 4 so it goes back to 1 (min) instead and repeat the cycle
  -- settingMode (present) : settingMode (next)
  -- 1 : 2
  -- 2 : 3
  -- 3 : 4
  -- 4 : 1
  ...
end
```
* Example: (decrease)
```lua
function init()
  ...
  settingMode = 4 -- initial status
  modeText = {"default", "inverted", "enhanced", "disabled"} -- since we have 4 numerically indexed fields, max value is 4
  ...
end

function draw()
  ...
  local pressed = false
  pressed, settingMode = UiCycleTextButton(settingMode, modeText, 220, 28, true)
  -- The button would display "disabled" after initialized
  -- since 5th argument is false, when player clicks on it, it would decrease settingMode by 1 each time, text would change accordingly
  -- if player press again when settingMode is 1, theoretically it should be 0, but 0 < 1 so it goes back to 4 (max) instead and repeat the cycle
  -- settingMode (present) : settingMode (next)
  -- 4 : 3
  -- 3 : 2
  -- 2 : 1
  -- 1 : 4
  ...
end
```

## `UiDrawSelectTab`
**A horizontally arranged select tab which can clearly display available options and current selected tab**
* Arguments:
```
list: [table] table containing title of tabs, indexed numerically from 1 to n, n is total number of tabs
selectVal: [number] current selected tab index
width: [number] width of entire selection tabs, each tab would be width/n
height: [number] height of entire selection tabs, each tab would be same as this height
font: [string](optional) path to title font, default: "bold.ttf"
size: [number](optional) title text size, default: 75% height
Hex0: [string](optional) hex colour code for none selected tab titles and tab outlines, default "ffffff"
Hex1: [string](optional) hex colour code for mouse hovered tabs, default "bbffbb"
Hex2: [string](optional) hex colour code for pressed tabs, default "909090"
Hex3: [string](optional) hex colour code for selected tab title, default "85ff85"
```
* Return:
```
selectVal: [number] newly selected tab index, or current tab index
```
* Example:
```lua
function init()
  ...
  optionTabs = {"main", "key binding", "settings", "help & info"}
  selectedTab = 1 -- initial selected tab
  ...
end

function draw()
  ...
  selectedTab = UiDrawSelectTab(optionTabs, selectedTab, 1880, 50)
  -- this would draw a selection tab with total length of 1880 and height of 50, 4 evenly divided tabs
  ...
end
```

## `UiDrawVertialSelectTab`
**A vertically arranged select tab, check [`UiDrawSelectTab`](#uidrawselecttab) for more details**
* Arguments:
```
list: [table] table containing title of tabs, indexed numerically from 1 to n, n is total number of tabs
selectVal: [number] current selected tab index
width: [number] width of entire selection tabs, each tab would be same as this width
height: [number] height of entire selection tabs, each tab would be height/n
font: [string](optional) path to title font, default: "bold.ttf"
size: [number](optional) title text size, default: 15% tab height
Hex0: [string](optional) hex colour code for none selected tab titles and tab outlines, default "ffffff"
Hex1: [string](optional) hex colour code for mouse hovered tabs, default "bbffbb"
Hex2: [string](optional) hex colour code for pressed tabs, default "909090"
Hex3: [string](optional) hex colour code for selected tab title, default "85ff85"
```
* Return:
```
selectVal: [number] newly selected tab index, or current tab index
```

## `UiHexDrawSlider`
**Draw a slider with background. The slider is automatically aligned to left (or top for vertical) therefore no need to calculate how far you should move it**
* Arguments:
```
picPath0: [string] path to slider picture
picPath1: [string] path to background picture
value: [number] slider current value
min: [number] slider minimum value
max: [number] slider maximum value
opt_gap: [number](optional) gap between slider frame and background frame, default 0 (no gap)
opt_direction: [string](optional) direction of slider, "x" for horizontal and "y" for vertical, default "x"
Hex0: [string](optional) hex colour code for background, default "404040"
Hex1: [string](optional) hex colour code for slider, default "ffffff"
```
* Return:
```
value: [number] new slider value, or remains same if no operation
done: [boolean] only true when user releases slider, otherwise false
```
* Example:
```lua
-- this piece of code is from ChatMP mod, with some changes to make it a proper example for this wiki
-- https://steamcommunity.com/sharedfiles/filedetails/?id=2906876609

local dotPic = "ui/common/box-solid-4.png"
local backPic = "ui/common/box-solid-4.png"
local newSetting, done = UiHexDrawSlider(dotPic, backPic, settingVal, 0, 400, 2)
if done then
  SetInt("savegame.mod.value", settingVal)
  -- value in savegame don't require constantly update while user is adjusting, so only update once finished
end
```

## `UiFormatValueUnit`
**Draw a formatted value with units as text (as shown below). Value and units are aligned to bottom**

![image](https://user-images.githubusercontent.com/70589524/228605964-a872e9ec-223c-4cbe-9bf5-210747725f42.png)
* Arguments:
```
value: [number] value to be displayed
unit: [string] unit of this value, if value have no unit, use "" (smpty string) instead
fontValue: [string](optional) font for value, default "regular.ttf"
fontUnit: [string](optional) font for unit, default "regular.ttf"
sizeValue: [number](optional) font size of value, default 30
sizeUnit: [number](optional) font size of unit, default 18
format: [string](optioanl) expected format of value, one specifier ONLY, default "%d" (decimal integer), check Lua Reference Manual* for more details
```
*: [Lua 5.1 Reference Manual: `string.format`](http://www.lua.org/manual/5.1/manual.html#pdf-string.format)
* Return:
```
none
```