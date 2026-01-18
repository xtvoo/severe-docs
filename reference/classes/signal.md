# Signal

## Constructor

### new
```lua
function Signal.new(): Signal
```
Creates a new Signal object.

## Methods

### connect
```lua
function Signal:connect(callback: (...any) -> ()): Connection
```
Connects the specified callback function to the signal.

### fire
```lua
function Signal:fire(... any): ()
```
Fires the signal, invoking all connected callbacks with the provided arguments.

### wait
```lua
function Signal:wait(): (... any)
```
Waits for the signal to be fired and returns the arguments passed to the Fire method.

### once
```lua
function Signal:once(callback: (...any) -> ()): Connection
```
Connects the specified callback function to the signal, but only for a single invocation.

## Classes

### Connection

#### disconnect
```lua
function Connection:disconnect(): ()
```
Disconnects the connection.
