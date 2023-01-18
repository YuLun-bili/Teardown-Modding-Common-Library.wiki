# Overview
Teardown game and Lua 5.1 does not have built-in support for number conversion across different bases*, so it's bit inconvenient when some problems can be easily solved using other number bases (such as binary)

Hex colour code and RGB (0~255) colour code are included in this library as well, 75% due to my personal preference, 25% as an application of number conversion functions

*: Lua 5.1 does have function `tonumber()` which can support converting any number string from base2 to base36 into base10
***
# Functions (Number Conversion)

## `BinToDec`
**Convert a binary number string to decimal number, this function is equivalent to Lua function `tonumber()`**
* Arguments:
```
binNum: [string] binary number string, without any prefix (such as '0b')
```
* Return:
```
decNum: [number] decimal number
```
* Example:
```lua
local valueBin = "1001" -- 0b1001
local value = BinToDec(valueBin) -- value now is 9
```

## `DecToBin`
**Convert a decimal number or number string to binary number string**
* Argument:
```
decNum: [string/number] decimal number or decimal number string
```
* Return:
```
binNum: [string] binary number string, without any prefix (such as '0b')
```
* Example:
```lua
local valueDec = 24
local value = DecToBin(valueDec) -- value now is "11000"
```

## `HexToDec`
**Convert a hexadecimal number string to decimal number, this function is equivalent to Lua function `tonumber()`**
* Arguments:
```
hexNum: [string] hexadecimal number string, without any prefix (such as '0x')
```
* Return:
```
decNum: [number] decimal number
```
* Example:
```lua
local valueHex = "a8" -- 0xa8
local value = HexToDec(valueHex) -- value now is 168
```

## `DecToHex`
**Convert a decimal number or number string to hexadecimal number string**
* Arguments:
```
decNum: [string/number] decimal number or decimal number string
```
* Return:
```
hexNum: [string] hexadecimal number string, without any prefix (such as '0x')
```
* Example:
```lua
local valueDec = 255
local value = DecToHex(valueDec) -- value now is "ff"
```

## `NumToBin`
**Convert a number string with any base from 2 to 36 to binary number table, numerically indexed from least significant (1) to most significant (n+1), or binary number string, from most significant to least significant, no prefix**
* Arguments:
```
numStr: [string] number string, without any prefix (such as '0b', '0x', etc.)
base: [number] base of the number string
opt_returnStr: [boolean](optional) return string rather than table, default false (return table)
```
* Return:
```
opt_returnStr (false/nil):
digitTable: [table] binary number table, numerically indexed from least significant (1) to most significant (n+1)
opt_returnStr (true):
digitStr: [string] binary number string, from most significant to least significant
```
* Example:
```lua
local value = "14" -- 14 in base 8
local binTable = NumToBin(value, 8) -- {0, 0, 1, 1}
local binStr = NumToBin(value, 8, true) -- "1100"
```

## `NumToDec`
**Convert a number string with any base from 2 to 36 to decimal number, this function is equivalent to Lua function `tonumber()`**
* Arguments:
```
numStr: [string] number string, without any prefix (such as '0b', '0x', etc.)
base: [number] base of the number string
```
* Return:
```
decNum: [number] decimal number
```
* Example:
```lua
local value = "14" -- 14 in base 8
local valueDec = NumToDec(value, 8) -- valueDec now is 12
```

## `NumToHex`
**Convert a number string with any base from 2 to 36 to hexadecimal number table, numerically indexed from least significant (1) to most significant (n+1), or hexadecimal number string, from most significant to least significant, no prefix**
* Arguments:
```
numStr: [string] number string, without any prefix (such as '0b', '0x', etc.)
base: [number] base of the number string
opt_hexTable: [boolean](optional) return number table in hexadecimal format (0~f), default false (0~15)
opt_returnStr: [boolean](optional) return string rather than table, default false (return table)
```
* Return:
```
opt_returnStr (false/nil):
digitTable: [table] hexadecimal number table, numerically indexed from least significant (1) to most significant (n+1). When opt_hexTable is true, values for each digit are in decimal (0~15), otherwise in hexadecimal (0~f)
opt_returnStr (true):
digitStr: [string] hexadecimal number string, from most significant to least significant
```
* Example:
```lua
local value = "478" -- 478 in base 10
local hexTableA = NumToHex(value, 10) -- {14, 13, 1}
local hexTableB = NumToHex(value, 10, true) -- {e, d, 1}
local hexStr = NumToHex(value, 10, nil, true) -- 1de
```

## Functions (Hex & RGB Conversion)

## `HexToRGB`
**Convert a Hex colour code to RGB colour channels**
* Argument:
```
hexColor: [string] hex colour code
opt_in255: [boolean](optional) true: return all channel values in 0~255 range; false: return all channel values in 0~1 range; default true
```
* Return:
```
r: [number] R channel value
g: [number] G channel value
b: [number] B channel value
```
* Example:
```lua
local r, g, b = HexToRGB("39c5bb") -- 57, 197, 187
```

## `RGBToHex`
**Convert a RGB colour table to Hex colour code**
* Argument:
```
RGBcolor: [table] table containing r, g, b channel values, indexed numerically from 1 to 3
opt_in255: [boolean](optional) true: channel values in range 0~255; false: channel values in range 0~1; default true
```
* Return:
```
hexColor: [string] Hex colour code string
```
* Example:
```lua
local hexColor = RGBToHex({102, 204, 255}) -- 66ccff
```