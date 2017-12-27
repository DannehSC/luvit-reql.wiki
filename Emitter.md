### To get the emitter:  
```Lua
local luvit_reql = require('luvit-reql')
local emitter = luvit_reql.emitter
```

## Methods
### `void` fire(eventName, ...)
To send an event to all listeners on an event
- eventName: string
- ...: *

### `string` on(eventName, listener)
To add a listener to an event, returns the emitter id
- eventName: string
- listner: function

### `string` once(eventName, listener)
To listen to an event once, returns the emitter id
- eventName: string
- listener: function

### `void` waitFor(eventName[, timeout])
To wait for an event
- eventName: string
- timeout: number

### `void` del(id)
To delete an emitter callback
- id: string