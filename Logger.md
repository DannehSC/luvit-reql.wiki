### To get the logger:  
```Lua
local luvit_reql = require('luvit-reql')
local logger = luvit_reql.logger
```

### Hard errors
```Lua
logger.hErr(data)
```

### Errors
```Lua
logger.err(data)
```

### Warnings
```Lua
logger.warn(data)
```

### Information
```Lua
logger.info(data)
```

### Debug
```Lua
logger.debug(data)
```