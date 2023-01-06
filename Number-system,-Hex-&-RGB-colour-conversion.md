# Overview
Teardown game and Lua 5.1 does not have built-in support for number conversion across different bases*, so it's bit inconvenient when some problems can be easily solved using other number bases (such as binary)

Hex colour code and RGB (0~255) colour code are included in this library as well, 75% due to my personal preference, 25% as an application of number conversion functions

*: Lua 5.1 does have function `tonumber()` which can support converting any number string from base2 to base36 into base10
***
# Functions

## Number Conversion

### `BinToDec`
**Convert a binary number string to decimal number**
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
### `DecToBin`
**Convert a decimal number or number string to binary number string**
* Argument:
```
decNum: [string/number] decimal number or decimal number string
```
* Return:
```
binNum: [string] binary number string, without any prefix (such as '0b')
```
*Example:
```lua
local valueDec = 24
local value = DecToBin(24) -- value now is "11000"
```
### `HexToDec`
**Convert a hexadecimal number string to decimal number**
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
### `DecToHex`

### `NumToBin`

### `NumToDec`

### `NumToHex`

## Hex & RGB Conversion

### `HexToRGB`

### `RGBToHex`