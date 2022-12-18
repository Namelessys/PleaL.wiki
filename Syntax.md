# Introduction
The main porpose of pleal is to expand the syntax of lua. Here is an overview over the syntax features introduced by pleal.

# Shortened arithmetic operations
In pleal you can use shortcuts for simple arithmetic operations.

Here is a list with shortcuts to use:
| Shortcut | Example | Description |
| - | - | - |
| ++ | `var++` or `var ++` | Adds 1 to to the variable |
| -- | `var--` or `var --` | Subtracs 1 from the variable |
| += | `var += x`| Adds x to the variable |
| -= | `var -= x`| Subtracts x from the variable |
| *= | `var *= x`| Multiplies the variable with x |
| /= | `var /= x`| Devides the variable by x |

# Variable embedding
Variable embedding allowes you to embed variables into strings by using a replacement prefix. Per default the prefix is `$`, but it can be changed globally using the [pleal configuration](https://github.com/MisterNoNameLP/pleal/wiki/Configuration).  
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

Keep in mind that the index of a table does not count as string per default, even tough it is inside a string. Meaning that `print("$tbl[$index]")` for example would produce misbehaviour. Only if you specifically use a string to index a table you can embed variables using the prefix. So the correct usage would be `print("$tbl['$index']")`.  
If you want to use a variable as index you can simply use `print("$tbl[index]")`.

If you want to concatenate a variable without a space inbetween them and the rest of the string you can capsule in the variable name using curly brackets (`{}`) per default.  
Example:
```lua
local var = 3
print("Var is: ${var}rd")
```
Output:
```
Var is: 3rd
```
The chars used to capsule in the variable name can be changed using the [pleal configuration](https://github.com/MisterNoNameLP/pleal/wiki/Configuration)