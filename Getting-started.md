# Installing
At first you have to install lua5.1+ on your machine. How you do that depends on your operating system and is not further explained here yet.

To install pleal you just have to get the [pleal.lua](https://github.com/MisterNoNameLP/pleal/blob/main/src/pleal.lua) file.

# Using pleal
To use pleal you have to convert a pleal script into lua code and then execute it.  
At the moment there is no official pleal converter tool, so you have to write some lua code to use pleal.
Below you see a few examples wich should be pretty self explanatory. For an real world example visit the [example](https://github.com/MisterNoNameLP/pleal/blob/main/example) folder in the repository.  
At some point there will be an official linux CLI converter, but probably not prior v1.0.


```lua
local pleal = require("pleal")
pleal.execFile("PATH_TO_PLEAL_SCRIPT")
```
```lua
local pleal = require("pleal")
pleal.exec("PLEAL_SCRIPT_STRING")
```
```lua
local pleal = require("pleal")
local luaCode = pleal.loadFile("PATH_TO_PLEAL_SCRIPT")
local func = loadstring(luaCode)
func()
```