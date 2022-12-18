# Introduction
The main porpose of pleal is to expand the syntax of lua. Here you can see what new syntax features pleal offers.

# Variable embedding
Variable embedding allowes you to embed variables into strings by using a replacement prefix. Per default the prefix is `$`, but it can be changed globally using the [pleal configuration](https://github.com/MisterNoNameLP/pleal/wiki/Configuration) as well as script specific utilizing the [conf line](https://github.com/MisterNoNameLP/pleal/wiki/Configuration#conf-line).  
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

You can even use nested variable embedding. For example you can embed a variable in an string used to index a table embedded into string.  
Example:
```lua
local index = 1
local tbl = {content_1 = "some string"}
print("Var is: $tbl['content_$index']")
```
Output:
```
Var is: some string
```

Keep in mind that the index of a table does not count as string per default, even tough it is inside a string. Meaning that `print("$tbl[$index]")` for example would produce misbehaviour. Only if you specifically use an string as table index you can use embedded variables. So the correct usage would be `print("$tbl['$index']")`