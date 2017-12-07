### Query one:
Fetch the data with the id `wow` from table `extreme` inside database `super`.
```Lua
connection().reql().db('super').table('extreme').get('wow').run()
```

### Query two: 
Insert the data with the id `wow` to the table `extreme` inside database `super`.
```Lua
connection().reql().db('super').table('extreme').insert({
    id = 'wow',
    data = {
	'this',
	'is',
	'cool'
    },
    this = 'cool query' 
}).run()
```