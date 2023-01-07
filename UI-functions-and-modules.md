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