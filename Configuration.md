# Introduction
There are 2 ways of configuring PleaL. The [global configuration](https://github.com/MisterNoNameLP/pleal/wiki/Configuration#global-configuration) wich is applied to all coverted scripts per default. And a script specific way defined in the scripts itself utilizing the [conf line](https://github.com/MisterNoNameLP/pleal/wiki/Configuration#script-specific-configuration). Both configuration methods are able to utilize all [avaiable settings](https://github.com/MisterNoNameLP/pleal/wiki/Configuration#settings).

# Global configuration
To globally configure PleaL you can use `pleal.setConf(conf)`, where `conf` is a table containing the settings you want to change.  
To get the current settings you can use `pleal.getConf()`, wich returns the current configuration table.

# Script specific configuration
You can specify script specific settings wich are overwriting the global settings.
To configure the behavior of PleaL for an spefic script you can utilize the conf line.  
The conf line is a special line of code added to the very top of the file and starts with `#?`. After the conf line prefix you set the settings you want to change like setting global variables, seperated by semicolons `;`.
Example:
```lua
#?setting1 = 1; setting2 = 2
```

Keep in mind that the config line have to be the first line of code.  

# Settings
Here is a list of all avaiable setting PleaL offers.

| setting | type (default) | description |
| - | - | - |
| removeConfLine | bool `false` | If this is set to true the conf line is removed from the converted script. This usualy is not necessary because, in normal circumstances, lua ignores the first line of code if it starts with an `#`. |
| replacementPrefix | char `$` | This setting defines the prefix used for [variable embedding](https://github.com/MisterNoNameLP/pleal/wiki/Syntax#variable-embedding). |
| varNameCapsuleOpener | char `{` | This char is used to start capsuleing in an variale name when [embedding a variable](https://github.com/MisterNoNameLP/pleal/wiki/Syntax#variable-embedding) into a string. |
| varNameCapsuleFinisher | char `}` | This char is used to end capsuleing in an variale name when [embedding a variable](https://github.com/MisterNoNameLP/pleal/wiki/Syntax#variable-embedding) into a string. |