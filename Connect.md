# Connection
To open a connection with luvit-reql you can do the following example.   
**Caution. This MUST be ran inside a coroutine.**
```Lua
local luvitReQL = require('luvit-reql')
local connection = luvitReQL.connect(options)
```

### Options
| Setting   | Default   | Type     |
| --------- | --------- | -------- |
| address   | 127.0.0.1 | string   |
| port      | 28015     | number   |
| user      | admin     | string   |
| password  |           | string   |
| db        | test      | string   |
| reconnect | false     | boolean  |
| reusable  | false     | boolean  |

#### Raw:
```lua
local options = {
    address = '127.0.0.1',
    port = 28015,
    user = 'admin',
    password = '',
    db = 'test',
    reconnect = false,
    reusable = false
}
```