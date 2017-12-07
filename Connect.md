# Connection
To open a connection with luvit-reql you can do the following example.   
**Caution. Recommended to be used inside coroutine.**
```Lua
local luvitReQL = require('luvit-reql')
luvitReQL.connect(options)
```
You may ask yourself, "what is options". Then I give you this.   
```
| Setting   | Default   | Accepted |
|-----------|-----------|----------|
| address   | 127.0.0.1 | string   |
| port      | 28015     | number   |
| user      | admin     | string   |
| password  |           | string   |
| db        | test      | string   |
| reconnect | false     | boolean  |
| reusable  | false     | boolean  |
```