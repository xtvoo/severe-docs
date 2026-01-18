# Library

## Globals

### assert
```lua
function assert<T>(value: T, message: string?): T
```
assert checks if the value is truthy; if it's not (which means it's false or nil), it raises an error. The error message can be customized with an optional parameter. Upon success the function returns the value argument.

### error
```lua
function error(obj: any, level: number?)
```
error raises an error with the specified object. When level is specified, the error raised is turned into a string that contains call frame information for the caller at level level.

### gcinfo
```lua
function gcinfo(): number
```
gcinfo returns the total heap size in kilobytes.

### getfenv
```lua
function getfenv(target: (function | number)?): table
```
Returns the environment table for target function.

### getmetatable
Returns the metatable for the specified object.

### next
Given the table `t`, returns the next key-value pair after `i` in the table traversal order.

### newproxy
Creates a new untyped userdata object; when `mt` is true, the new object has an empty metatable that can be modified using `getmetatable`.

### print
Prints all arguments to the standard output, using Tab as a separator.

### rawequal
Returns true iff a and b have the same type and point to the same object (for garbage collected types) or are equal (for value types).

### rawget
Performs a table lookup with index k and returns the resulting value, bypassing metatables/__index.

### rawset
Assigns table field k to the value v, bypassing metatables/__newindex.

### select
When called with '#' as the first argument, returns the number of remaining parameters passed. Otherwise, returns the subset of parameters starting with the specified index.

### setfenv
Changes the environment table for target function to env.

### setmetatable
Changes metatable for the given table.

### tonumber
Converts the input string to the number in base `base` (default 10) and returns the resulting number.

### tostring
Converts the input object to string and returns the result.

### type
Returns the type of the object, which is one of "nil", "boolean", "number", "vector", "string", "table", "function", "userdata", "thread", or "buffer".

### typeof
Returns the type of the object; for userdata objects that have a metatable with the `__type` field and are defined by the host (not newproxy), returns the value for that key.

### ipairs
Returns the triple (generator, state, nil) that can be used to traverse the table using a for loop (array-like part).
