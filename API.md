# Introduction
PleaL  offers a simple API to implement PleaL  scripts into your existing lua peojects.

# API functions
| Function | Arguments | Return values | Description |
| - | - | - | - |
| getVersion | None | Version (string) | Returns the version. |
| getConnf | None | Config (table) | Returns the current [global configuration](https://github.com/MisterNoNameLP/pleal/wiki/Configuration#global-configuration). |
| getConnf | New settings (string) | None | Sets settings in the [global configuration](https://github.com/MisterNoNameLP/pleal/wiki/Configuration#global-configuration). |
| parse | PleaL script (string) | Lua script (string) | Converts the given PleaL script and returns native lua code. |
| parseFile | Path to PleaL script (string) | Lua script (string) | Converts PleaL script at the given path and returns native lua code. |
| exec | PleaL script (string) | Success (bool), ... | Executes the given PleaL script and returns whatever the script returns.  |
| exec | Path to PleaL script (string) | Success (bool), ... | Executes the given PleaL script and returns whatever the script returns.  |