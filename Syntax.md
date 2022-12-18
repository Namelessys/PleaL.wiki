# Introduction
The main porpose of pleal is to expand the syntax of lua. Here you can see what new syntax features pleal offers.

# Variable embedding
Variable embedding allowes you to embed variables into strings by using a replacement prefix. Per default the prefix is `$`, but can be changed globally using the [peal configuration](https://github.com/MisterNoNameLP/pleal/wiki/Configuration) as well as scripts specific utilizing the [conf line](https://github.com/MisterNoNameLP/pleal/wiki/Configuration#conf-line).

Example:
```lua
local var = 3
print("Var is: $var")
```
Output:
```
Var is: 3
```

