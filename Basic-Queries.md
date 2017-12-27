### Fetching Data
Fetch data from and id in a table in a database
```lua
connection().reql().db('database').table('table').get('id').run()
```

### Inserting Data
Insert data into a table in a database  
This data is required to be JSON compatiable; No Functions, Userdata or Coroutines
```lua
connection().reql().db('database').table('table').insert({
    id = 'id',
    data = {
        'arrays',
        'are',
        'cool'
    },
    these = 'keys work',
    too = true
}).run()
```