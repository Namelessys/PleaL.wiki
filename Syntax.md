# Introduction
The main porpose of pleal is to expand the syntax of lua. Here you can see what new syntax features pleal offers.

# Variable embedding
Variable embedding allowes you to embed variables into strings by using a replacement prefix. Per default the prefix is `$`, but can be changed globally using the [peal configuration](https://github.com/MisterNoNameLP/pleal/wiki/Configuration) as well as scripts specific utilizing the [conf line](https://github.com/MisterNoNameLP/pleal/wiki/Configuration#conf-line).  
Embedded variables always gets converted to a string using lua intern `tostring` function.  

Example:
```lua
local tbl = {var = 3}
print("Var is: $tbl['var']")
```
Output:
```
Var is: 3
```

If you can even use variable embedding inside a string you use as table index.
Code:
```lua
local index = "var"
local tbl = {var}
print("Var is: $tbl['$index']")
```
Output:
```
Var is: 3
```

Keep in mind that the index of a table does not count as string per default, even tough it is inside a string. Meaning that `print("$tbl[$index]")` for example would produce misbehaviour. Only if you specifically use an string as table index embedded variables gets resolved. So the correct usage would looks like `print("$tbl['$index']")`