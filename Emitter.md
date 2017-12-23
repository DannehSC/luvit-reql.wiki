### To get the emitter:  
```Lua
local luvit_reql = require('luvit-reql')
local emitter = luvit_reql.emitter
```

### To send an event to all listeners on an event:  
```Lua
emitter:fire(eventName, ...)
```
>Returns nothing

### To add a listener to an event:  
```Lua
emitter:on(eventName, function(...)
    print(...)
end)
```
>Returns an id

### To listen to an event once:  
```Lua
emitter:once(eventName, function(...)
    print(...)
end)
```
>Returns an id

### To wait for an event:  
```Lua
emitter:waitFor(eventName, [timeout])
```
>Returns nothing

### To delete an emitter callback:  
```Lua
emitter:del(id)
```
>Returns nothing