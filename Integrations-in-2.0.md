# Bindings v6.0

Version 6.0 includes all new bindings support for different interfaces.

Currently included are bindings for:
* SmartThings/Hubitat
* Vera
* InfluxDB

### SmartThings/Hubitat
Add/configure the following under `interfaces` in `config.json`.

```
       "smartThings": {
        "name": "SmartThings/Hubitat",
        "enabled": true,
        "fileName": "smartThings-Hubitat.json",
        "globals": {},
        "options": {
          "host": "192.168.0.2", // your ip
          "port": 39501 // default port
        }
      },
```

### Vera
Add/configure the following under `interfaces` in `config.json`.
```
       "vera": {
        "name": "Vera",
        "enabled": false,
        "fileName": "vera.json",
        "vars": {
          "deviceId": 0
        },
        "options": {
          "host": "",
          "port": 3480
        }
      }
```

## Customize the bindings
You may want to customize the bindings and what information is sent to the bound service.  The bindings files referenced in the configurations can be found in `web/bindings` directory.  

#### "@bind=read_this;"
Events and data can be bound with `@bind=somejs;`.  The bindings will replace the "somejs" with valid javascript.  

See [data structures](https://github.com/tagyoureit/nodejs-poolController/wiki/Version-6-Data-Structures) for a list of events and the associated data.
* eventName = name of the socket output event 
* data = the data that is sent with the output event


### HTTP Bindings

In the json files are a context section at top:
```js
//(example from SmartThings template)
  "context": {
    "name":  "SmartThings",  // name of the binding
    "vars": {},  // not used
    "options": {
      "method": "NOTIFY",  // PUT/GET/Notify/ etc.  Valid http methods.
      "path": "/notify",   // URL path
      "headers": { // add/modify any HTTP headers here
        "CONTENT-TYPE": "application/json",  
        "X-EVENT-TYPE": "@bind=eventName;"
      }
    }
  }

```

The `events` section is an array of objects that will be parsed:

```js
    // an example
    {
      "name": "justAnExample", // this name must match the eventName or "*" for a catchall eventName
      "description":  "Shows how the binding can be used to send variable data to SmartThings.  This can be any combination of data.",
      // the example below binds the body of the HTTP notify event to a JSON string that will be parsed with the sample data
      "body": "{\"air\":\"@bind=data.air;@bind=data.units.name.substring(0, 1);\", \"total\":@bind=data.solar + data.waterSensor1;, \"status\":\"@bind=state.equipment.model;\"}",
      "options": {
        "headers": { // headers that will overwrite or append to the context headers in the HTTP call
          "X-EVENT2": "new_header"
        }
      },
      "enabled": true // optional boolean to disable this event
    }
```

### Influx bindings
These work in a similar way to the HTTP bindings with some changes.

```js
// Context section
"context": {
    "name": "InfluxDB",
    "options": {
      "tags": [ // these are global tags that will be added to every point written
        {
          "name": "sourceIP",
          "value": "@bind=Server_1.webApp.ip();"
        },
        {
          "name": "sourceApp",
          "value": "njspc"
        }
      ]
    }
  }
```

### InfluxDB
Add/configure the following under `interfaces` in `config.json`.
```
       "influxDB": {
        "name": "InfluxDB",
        "type": "influx",
        "enabled": true,
        "fileName": "influxDB.json",
        "options": {
          "protocol": "http",  // http/https
          "host": "192.168.0.1",
          "port": 32770,
          "username": "",  // optional
          "password": "",  // optional
          "database": "pool",
          "retentionPolicy": "autogen"
        }
      }
```

The events section is an array of events but these define the points, measurements, tags and fields.  
```js
// events section
{
      "name": "body",
      "description": "Bind bodies to measurements",
      "points": [
        {
          "measurement": "bodyTemps",
          "storePrevState": true, // optional, special boolean to write the prev state of the boolean 1s before the new state.
                                  // see https://community.influxdata.com/t/storing-duration-in-influxdb/4669
          "tags": [ // tags that will be added to the point written 
            {
              "name": "heatMode",
              "value": "@bind=data.heatMode.desc;"
            },
            {
              "name": "heatStatus",
              "value": "@bind=data.heatStatus.desc;"
            },
            {
              "name": "body",
              "value": "@bind=data.name;"
            }
          ],
          "fields": [ // fields that will be added to the point written
            {
              "name": "@bind=data.name;",
              "value": "@bind=data.temp;",
              "type": "int"  // int, float, boolean or string
            },
            {
              "name": "@bind=data.name+'Setpoint';",
              "value": "@bind=data.setPoint;",
              "type": "int"
            }
          ]
        }
      ]
    }
```

# Integrations v2.0 - v5.3

Starting with 2.0, you can easily add integrations.  These would be middleware that would listen for output from the program and then do something with it.

## Listening

The listening part consists of Socket.IO events.  These events are:

1. Socket#circuit
1. Socket#time
1. Socket#temp
1. Socket#pump
1. Socket#heat
1. Socket#schedule
1. Socket#chlorinator
1. Socket#search
1. Socket#all

These are the same Socket.IO events that drive the bootstrap UI.

## Setup

1.  In 'config.json', add a new entry under "Integrations"  Our sample will be `outputToConsole`.

```
    "Integrations": {
        "outputToConsole": 1
    },
```

You can disable the integration by setting this value to 0.

1.  (optional) Add a section to `config.json` with any parameters that you want to pass to the integration

```
    "outputToConsole": {
      "level": "info"
    },
```

## JS File

Now that you are telling the app about the file, create a file with the same name in the `./integrations` directory.  This sample would be called `./integrations/outputToConsole.js`

### Contents of file

The file needs to have certain components included.  The skeleton of the file should be:
```
module.exports = function(container) {

    var io = container.socketClient
    var socket = io.connect('https://localhost:3000', {
        secure: true,
        reconnect: true,
        rejectUnauthorized: false
    });

    function init() {
        container.logger.verbose('outputToConsole Loaded')
    }

    return {
        init: init
    }
}
```

## Subscribing to Sockets

To listen to the events, simply call them like:
```
    //This is a listener for the time event.  data is what is received.
    socket.on('time', function(data){
      console.log('The time was broadcast, and outputToConsole received it.  The time is: %s', JSON.stringify(data))
    })
```

`data` is a JSON object and can be parsed through.  It varies depending upon the event that is listening.

# Included integrations

## outputToSocketExample
A sample that shows how to connect with the base code.
    
Add the following to your `config.json` at the same level as the poolController.

    ```
    "integrations": {
        "outputSocketToConsoleExample": 1
    },
    "outputSocketToConsoleExample": {
        "level": "warn"
    }
    ```

## socketISY
An integration to connect the poolController app to your ISY hub.

Add the following to your `config.json` at the same level as the poolController.

```
 "socketISY": {
        "username": "blank",
        "password": "blank",
        "ipaddr": "127.0.0.1",
        "port": 12345,
        "Variables": {
            "chlorinator": {
                "saltPPM": 16
            },
            "pump": {
                "1": {
                    "watts": 25,
                    "rpm": 24,
                    "currentprogram": 13,
                    "program1rpm": 10,
                    "program2rpm": 11,
                    "program3rpm": 12,
                    "program4rpm": 13,
                    "power": 14,
                    "timer": 15
                }
            },
            "circuit": {
                "1": {
                    "status": 8
                },
                "2": {
                    "status": 3
                },
                "3": {
                    "status": 2
                }
            },
            "temperatures": {
                "poolTemp": 17,
                "spaTemp": 18,
                "airTemp": 19,
                "spaSetPoint": 20
            }
        }
    }
```
