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
Information related to the status of the controller.  This event is emitted at least every minute since the time values are to the minute.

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
| Y | Y | mode | enumObject | The extended operation mode for the panel.  This can include auto, timeout, or service.
| Y | Y | status | enumObject | The extended status code for the pool Controller.  Values include initializing, ready, loading.  When the panel is initializing or loading the percent of completion is detailed in the percent property.
| Y | Y | time | string | ISO string representation of the current date and time from the OCP.|

### 2. Body
The body object contains state data related to a specified body.  Depending on your configuration there can be up to 4 bodies maintained Pool Controller.

Socket Event: **body**

Data Sample
```json
{
   "id": 1,
   "name": "Pool",
   "circuit": 6,
   "isOn": true,
   "setPoint": 88,
   "temp": 81,
   "heatMode": {"val": 5, "name": "solar", "desc": "Solar Only"},
   "heatStatus": {"val": 2, "name": "solar", "desc": "Solar"}
}
```
Property Definitions
| *Touch | *Center | Name | Type | Comments |
| :---:  | :---:   | -----| ---- | -------- |
| N | Y | id | number | The body identifier in Pool Controller. |
| Y | Y | name | string | The name of the body identified. |
| Y | Y | circuit | number | The associated circuit id that is associated with the body.  For most installations this will be 1 for the spa and 6 for the pool.  However, in dual body and multi-body systems this will be the represented circuit id from the i10x or i5x expansion panel |
| Y | Y | isOn | boolean | Indicates whether the body is currently on.
| Y | Y | setPoint | number | Target temperature setpoint for the body.
| Y | Y | temp | number | The water temperature for the body.  If the body is not currently on then this will be the last recorded temperature prior to the body being turned off.
| Y | Y | heatMode | enumObject | One of the valid heat modes for body that determine how the pool will be heated to attain the setpoint.  This can be off, heater, solar, heatPump, solarPref, or heatPumpPref |
| Y | Y | heatStatus | enumObject | Indicates the current heater operation for the body.  This will be one of the valid heat status' for the configuration.  Valid status' include off, heater, solar, heatPump.

### 3. Temps
Provides the state of all the temperature data associated with the controller.

Socket Event: **temps**

Data Sample
```json
{
   "air": 89,
   "solar": 107,
   "waterSensor1": 85,
   "waterSensor2": 0,
   "bodies": [],
   "units": {"val": 0, "name": "F", "desc": "Fahrenheit"}
}
```
Property Definitions
| *Touch | *Center | Name | Type | Comments |
| :---:  | :---:   | -----| ---- | -------- |
| Y | Y | air | number | The current temperature from the air temperature sensor. |
| Y | Y | solar | number | The current temperature from the solar temperature sensor. |
| Y | Y | waterSensor1 | number | The current temperature from the first water sensor. |
| Y | Y | waterSensor2 | number | The current temperature from the second water sensor.  NOTE: This will not be emitted for shared body configurations.
| N | Y | waterSensor3 | number | The current temperature from the third water sensor.  NOTE: This will not be emitted for configurations where expansion 1 is not installed.
| N | Y | waterSensor4 | number | The current temperature from the fourth water sensor.  NOTE: This will not be emitted for configurations where expansion 2 or 3 is not installed.
| Y | Y | bodies | body[] | An array of all the bodies configured on the OCP.  See [body object](#2-body)
| Y | Y | units | enumObject | One of the valid temperature units from the panel.  This will be either F or C. |

### 4. Circuit
Provides the state of an aux-circuit assigned to the OCP.

Socket Event: **circuit**

Data Sample
```json
{
   "id": 5,
   "name": "Pool Light",
   "isOn": true,
   "showInFeatures": true,
   "eggTimer": 720,
   "type": {"val": 7, "name": "intellibrite", "desc": "Intellibrite"},
   "lightingTheme": {"val": 7, "name": "romance", "desc": "Romance"}
}
```
Property Definitions
| *Touch | *Center | Name | Type | Comments |
| :---:  | :---:   | -----| ---- | -------- |
| Y | Y | id | number | The id of the circuit on the panel. |
| Y | Y | name | string | The name of the circuit. |
| Y | N | nameId | number | The ordinal for the name for *Touch panels.  NOTE: This will not be emitted for IntelliCenter |
| Y | Y | isOn | boolean | Indicates whether the circuit is in the on or off state. |
| Y | Y | showInFeatures | boolean | Indicates whether the showInFeatures flag has been set for the circuit.  NOTE: This is available on IntelliTouch and IntelliCenter to hide circuits that would appear on the main panel display.  For EasyTouch this will be set to false when the name is set to not used.
| Y | Y | eggTimer | number | The current egg timer setting for the circuit in minutes.
| Y | Y | type | enumObject | One of the supported circuit functions or types associated with the model of OCP.
| N | Y | lightingTheme | enumObject | The currently selected lighting theme for color changing light circuits.  NOTE: This will not be emitted for *Touch controllers or circuits that are not declared as a theme enabled light.
| Y | Y | level | number | When the circuit is a dimmer circuit this is the percentage level of the dimmer. 0-100 |

### 5. Feature
Provides the state of a feature assigned to the OCP.

Socket Event: **feature**

Data Sample
```json
{
   "id": 130,
   "name": "Sheer Descent",
   "isOn": true,
   "showInFeatures": true,
   "eggTimer": 720,
   "type": {"val": 0, "name": "generic", "desc": "Generic"}
}
```
Property Definitions
| *Touch | *Center | Name | Type | Comments |
| :---:  | :---:   | -----| ---- | -------- |
| Y | Y | id | number | The id of the feature on the panel. |
| Y | Y | name | string | The name of the feature. |
| Y | N | nameId | number | The ordinal for the name for *Touch panels.  NOTE: This will not be emitted for IntelliCenter |
| Y | Y | isOn | boolean | Indicates whether the feature is in the on or off state. |
| Y | Y | showInFeatures | boolean | Indicates whether the showInFeatures flag has been set for the feature.  NOTE: This is available on IntelliTouch and IntelliCenter to hide circuits that would appear on the main panel display.  For EasyTouch this will be set to false when the name is set to "not used."
| Y | Y | eggTimer | number | The current egg timer setting for the feature in minutes.
| Y | Y | type | enumObject | One of the supported feature functions or types associated with the model of OCP.

### 6. Circuit Group
Provides the state of a circuit group assigned to the OCP.

Socket Event: **feature**

Data Sample
```json
{
   "id": 194,
   "name": "Water Features",
   "isOn": true,
   "showInFeatures": true,
   "eggTimer":720,
   "equipmentType": "circuitGroup",
   "circuits": []
}
```
Property Definitions
| *Touch | *Center | Name | Type | Comments |
| :---:  | :---:   | -----| ---- | -------- |
| Y | Y | id | number | The id of the group on the panel. |
| Y | Y | name | string | The name of the group. |
| Y | N | nameId | number | The ordinal for the name for *Touch panels.  NOTE: This will not be emitted for IntelliCenter |
| Y | Y | isOn | boolean | Indicates whether the feature is in the on or off state. |
| Y | Y | showInFeatures | boolean | Indicates whether the showInFeatures flag has been set for this group.  NOTE: This is available on IntelliTouch and IntelliCenter to hide circuits that would appear on the main panel display.  For EasyTouch this will be set to false when the name is set to "not used."
| Y | Y | type | enumObject | One of the supported circuit group types.
| Y | Y | circuits | equiment[] | An array containing the grouped equipment items on the circuit group.  Each element will represent a [Circuit object](#4-Circuit) or a [Feature object](#5-Feature).  An equipmentType property on each element of the array will indicate which type it is. |


