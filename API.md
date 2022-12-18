# Introduction
PleaL  offers a simple API to implement PleaL  scripts into your existing lua peojects.

# API functions
Arguments marked with `*` are optional.
| Function | Arguments | Return values | Description |
| - | - | - | - |
| getVersion | None | Version (string) | Returns the version. |
| getLogFunctions | None | Log (function), Warn (function), Error (function), Debug log (function) | Return the various logging functions used to print out what happens. | 
| setLogFunctions | *Log (function), *Warn (function), *Error (function), *Debug log (function) | None | Sets the various logging functions used to print out what happens. If log is nil logging is disabled. This does not have to affect warn or error. These functions can be set seperatly to print our warns or errors. If warn or error are nil it uses the log function. | 
| getConf | None | Config (table) | Returns the current [global configuration](https://github.com/MisterNoNameLP/pleal/wiki/Configuration#global-configuration). |
| getConf | New settings (string) | None | Sets settings in the [global configuration](https://github.com/MisterNoNameLP/pleal/wiki/Configuration#global-configuration). |
| parse | PleaL script (string) | Lua script (string) | Converts the given PleaL script and returns native lua code. |
| parseFile | Path to PleaL script (string) | Lua script (string) | Converts PleaL script at the given path and returns native lua code. |
| exec | PleaL script (string) | Success (bool), ... | Executes the given PleaL script and returns whatever the script returns.  |
| exec | Path to PleaL script (string) | Success (bool), ... | Executes the given PleaL script and returns whatever the script returns. |