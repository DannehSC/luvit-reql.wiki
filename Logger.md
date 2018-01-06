### To get the logger:  
```Lua
local luvit_reql = require('luvit-reql')
local logger = luvit_reql.logger
```

## Properties
### harderr(data)
Hard errors, logging data in red and ending the process

### err(data)
Soft errors, logging data in red and not ending the process

### warn(data)
Soft warns, logging data in orange and not ending the process

### info(data)
Spits out data in blue

### debug(data)
Spits out data in blue with yellow text