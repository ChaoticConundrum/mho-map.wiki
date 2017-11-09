## General Communication

### All request information must have
```
{
    "seq": <id>,
    "func": "<function>",
}
```

If <function> takes arguments, they are named in
```
"args" : { "param": "value", ... }
```

### All response information will have
```
{
    "seq": <id>,
    "status": "success", (or "failure")
}
```

and either (on success):
```
"resp": { ... }
```
or on failure:
```
"reason": "error string"
```

- Commands can be tested by connecting through telnet
- All times are seconds from epoch in floats (123456.123456)

### Version
#### Request
```
{
    "seq": 0,
    "func": "version"
}
```

#### Response
```
{
    "seq": 0,
    "resp": {
        "version": "0.1.0"
    }   
}
```

### Data Range
#### Request
```
{
    "seq": 0,
    "func": "fetch_data_by_node",
    "args": {
        "start": 123.000,
        "end": 124.000,
        "ids": [0, 1, 4] // device ids
    }   
}
```

#### Response
```
{
    "seq": 0,
    "resp": {
        "0": [
            {
                "node_id": 0,
                "time": 12345,
                "power": 100,
                "raw_value", 100
            },  
            {
                "node_id": 0,
                "time": 12346,
                "power": 50,
                "raw_value", 50
            }   
        ],  
        "1": [
            {
                "node_id": 1,
                "time": 12345,
                "power": 100,
                "raw_value", 100
            },  
            {
                "node_id": 1,
                "time": 12346,
                "power": 50,
                "raw_value", 50
            }   
        ],  
        "4": [
            {
                "node_id": 4,
                "time": 12345,
                "power": 100,
                "raw_value", 100
            }   
        ]
    }   
}
```

### Topology
#### Request
```
{
    "seq: 0,
    "func": "get_all_nodes"
}
```

#### Response
```
{
    "seq": 0,
    "resp": {
        "0": {
            "node_id": 0,
            "parent_id": 0,
            "description": "node 0",
            "time_added": 1555.13213,
            "time_removed": 20000.0002
        },
        "1": {
            "node_id": 1,
            "parent_id": 0,
            "description": "node 1",
            "time_added": 1555.13213,
            "time_removed": 20000.0002
        },
        "2": {
            "node_id": 2,
            "parent_id": 0,
            "description": "node 2",
            "time_added": 1555.13213,
            "time_removed": 20000.0002
        },
        "3": {   
            "node_id": 3,
            "parent_id": 2,
            "description": "node 3",
            "time_added": 1555.13213,
            "time_removed": 20000.0002
        },  
        "4": {
            "node_id": 4,
            "parent_id": 3,
            "description": "node 4",
            "time_added": 1555.13213,
            "time_removed": 20000.0002
        }
    }
}
```

### Get All Devices 
#### Request
```
{
    "seq": 0,
    "func": "get_all_devices"
}
```

#### Response (see notes below)
```
{
    "seq": 0,
    "resp": {
        "3": {
            "driver_id": 3,
            "device_id": 3,
            "description": "device 3",
            "node_id": 3,
            "calibration": 5.44,
            "address": "192.168.0.2:8081",
            "state": 1 // active
        },
        "6": {
            "driver_id": 3,
            "device_id": 6,
            "description": "device 6",
            "node_id": -1, // inactive
            "calibration": 5.44,
            "address": "192.168.0.3:8081",
            "state": 0 // inactive
        }
    }
}
```

Note that:
- state == 1 => active
- state == 0 => inactive (and should have node_id == -1)

### Get Available Drivers
#### Request
```
{
    "seq": 0,
    "func": "get_all_drivers"
}
```

#### Response
```
{
    "seq": 0,
    "resp": {
        "0": {
            "name": "faux-driver",
            "driver_id": 0,
            "user_description": "i loaded this cause yea",
            "driver_description": "this module does xyz",
        },
        "1": {
            "name": "real-fake-driver",
            "driver_id": 1,
            "user_description": "different module...",
            "driver_description": "this module does pqr",
        },
    }
}
```

user_description can be changed by the user, driver_description cannot.

### Create New Device
#### Request
```
{
    "seq": 0,
    "func": "create_device",
    "args": {
        "driver_id": 3,
        "description": "device 7",
        "node_id": -1,
        "calibration": 5.43,
        "address": "192.168.0.3:8081",
    }
}
```

Note that everything in "args" should be the same as what gets returned by get_all_devices, except the device_id and state (state is computed automatically based on node_id).

#### Response
```
{
    "seq": 0.
    "resp": {
        "status": "success", (or "failure")
        "device": {
            "driver_id": 3,
            "device_id": 7,
            "description": "device 7",
            "node_id": -1,
            "calibration": 5.43,
            "address": "192.168.0.3:8081",
            "state": 0
        }
    }
}
```

### TODO
Create node, remove node, remove device, add branch (add node?), remove branch (remove node?), edit node, edit driver, edit device