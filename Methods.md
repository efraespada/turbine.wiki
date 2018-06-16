Client methods can be used in multiple processes/clusters.

#### server
Starts Turbine server on a different process. This should be called first when your API is starting.
```javascript
turbine.server();
```
```bash
╭───────────────────╮
│                   │
│                   │
│      turbine      │
│                   │
│                   │
╰───────────────────╯
starting ..
Indexed 22793.
started on 4005 (15.749 secs)
0 op/sec
```
Once Turbine is started, you can use client methods.
#### get
Client method that looks for an object on the given path.
```javascript
turbine.get("databaseA", "/users/usersA").then(function(user) {
    console.log(JSON.stringify(user))
});
```
#### post
Client method that updates or removes an object on the given path passing another object or null.
```javascript
turbine.post("databaseB", "/users/usersB", newUser).then(function() {
    console.log("stored")
});
```
#### query
Client method that looks for an object on the given path for the conditions passed.
```javascript
turbine.query("databaseA", "/users/*", { name: "Matt" }).then(function(users) {
    for (let user in users) {
        console.log(JSON.stringify(users[user]))
    }
});
```

