# WebsocketClient

## Functions

### new
```lua
function WebsocketClient.new(url: string) -> WebsocketClient
```

## Methods

### Disconnect
```lua
function WebsocketClient:Disconnect() -> ()
```

### Send
```lua
function WebsocketClient:Send(message: string, is_binary: boolean?) -> ()
```

## Events

### DataReceived
```lua
WebsocketClient.DataReceived(payload: string, is_binary: boolean?)
```
