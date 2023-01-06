# Overview
Teardown game and Lua 5.1 does not have built-in support for number conversion across different bases*, so it's bit inconvenient when some problems can be easily solved using other number bases (such as binary)

Hex colour code and RGB (0~255) colour code are included in this library as well, 75% due to my personal preference, 25% as an application of number conversion functions

*: Lua 5.1 does have function `tonumber()` which can support converting any number string from base2 to base36 into base10
# Functions
## Number Conversion
### `BinToDec`
#### Convert a binary number string to decimal number
### `DecToBin`
### `HexToDec`
### `DecToHex`
### `NumToBin`
### `NumToDec`
### `NumToHex`
## Hex & RGB Conversion
### `HexToRGB`
### `RGBToHex`