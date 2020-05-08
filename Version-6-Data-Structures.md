# Data Structures for v6.x

Version 6.x uses two sets of data structures to control the pool.  These include the configuration structures and the state structures.  

The configuration structures define the connected equipment, features, and settings associated with the pool control.  Most of this information is obtained automatically from your outdoor control panel (OCP) during the initialization phase of the Pool Controller application.

State data is obtained over time as you control the pool.  Pool Controller, inspects these changes, and maintains the current state within the application.  The way these two sets of information work together is illustrated in the following scenario.

With the application attached through RS485 to your Pool's OCP information is broadcast the indicates what type of panel exists (e.g. IntelliTouch, EasyTouch, IntelliCenter...) on the bus.  From there, Pool Controller asks the panel what equipment is installed and stores this configuration information for late use.  If you turn on the spa, for instance the OCP will broadcast that the spa has been turned on, the heater is now on, and the pump is running at a specified flow/rpm.  The Pool Controller will manage all these states and dispatch the changes to any web clients and interfaces connected to the Pool Controller.

## Configuration Data Structures

## State Data Structures
State data structures are emitted from the web socket interface and any subscribed interface clients.  Data emitted to interface bindings as well as web sockets follow these formats for the state data.  

Data types that are declared as enumObject are extended enumerations that provide data for the specified property.  These at a minimum will contain an enumerated value, a normalized name, and a description.  The will have the form.
``` {"val":<number>, "name": <string>, "desc": <string>} ```

For available interfaces see the specific wiki for the interface.

### 1. Controller
Socket Event: **controller**

Data Sample
```json
{
   "adjustDST": true,
   "batteryVoltage": 4.2,
   "freeze": false,
   "mode": {"val": 0, "name": "auto", "desc": "Auto"},
   "status": {"val": 1, "name": "ready", "desc": "Ready", "percent": 100},
   "time": "2020-05-08T12:30:01.000-700"
}
```
Property Definitions
| *Touch | *Center | Name | Type | Comments |
| :---:  | :---:   | -----| ---- | -------- |
| N | Y | batteryVoltage | number | The current voltage reported for the OCP backup battery. |
| Y | Y | adjustDST | boolean | Indicates whether the panel has adjusted for DST |
| Y | Y | freeze | boolean | True if freeze protection is currently active |
| Y | Y | mode | object | The extended operation mode for the panel.  This can include auto, timeout, or service.
| Y | Y | status | object | The extended status code for the pool Controller.  Values include initializing, ready, loading.  When the panel is initializing or loading the percent of completion is detailed in the percent property.
| Y | Y | time | string | ISO string representation of the current date and time from the OCP.|
