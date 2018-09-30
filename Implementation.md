```bash
npm install @efraespada/turbine --save
```
[Dependencies](https://github.com/efraespada/turbine/network/dependencies) used.

#### Initialization
Define the list of databases to manage in `databases` index.
```javascript
const Turbine = require('@efraespada/turbine');
let turbine = new Turbine({
    "turbine_port": 4004,
    "turbine_ip": "http://localhost",
    "databases": ["database"],
    "debug": true
});

turbine.server();
```
Once Turbine is started, `data` folder is created to manage and store data. This package contains server and client methods. For external node processes install and implement Turbine for use [client methods](https://github.com/efraespada/turbine/wiki/Methods).

### Kill Blocked Processes
```bash
sudo kill `sudo lsof -t -i:4006`
```