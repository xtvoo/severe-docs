# Globals

## Functions

### loadstring
```lua
function loadstring(code: string, chunk: string): (...) -> (... any)?
```
This function is deprecated, use `compile` and `load` instead.

### pointer_to_userdata
```lua
function pointer_to_userdata(address: number): userdata
```
Converts the address into a userdata for usage with memory functions, if the address is a valid instance, it is converted to match the specified class.

### delfile
```lua
function delfile(path: string): ()
```

### writefile
```lua
function writefile(path: string, content: string): ()
```
Whitelisted extensions are: .lua, .txt, .md, .png, .dds, .bin, .gif, .jpg.

### isfile
```lua
function isfile(path: string): boolean
```

### loadfile
Reads the file contents, and interprets it as Luau source-code.

### dofile
Similar to `loadfile`, however instead of returning a callback, it directly calls it.

### readfile

### delfolder

### makefolder

### isfolder

### isrbxactive

### isrightpressed

### isleftpressed

### smoothmouse_exponential

### smoothmouse_linear

### mouse1press

### mouse2press

### mouse2click

### mouse1click

### keypress

### keyrelease

### getpressedkeys

### getpressedkey

### setclipboard

### getmouseposition

### send_notification

### queue_on_teleport

### block_roblox_window

## References
- `game` ([DataModel](https://v-severe.gitbook.io/docs/reference/engine/datamodel))
- `workspace` ([Workspace](https://v-severe.gitbook.io/docs/reference/engine/workspace))
