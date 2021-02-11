These instructions provided courtesy of [@miamijerry](https://github.com/miamijerry)

# Enable MQTT

 Configure the following items under interfaces in config.json.
>
> Open terminal and paste
>
> `nano /home/pi/nodejs-poolController/config.json`
>
```json
 "mqtt": {
     "name": "MQTT",
     "type": "mqtt",
     "enabled": true,
     "fileName": "mqtt.json",
     "globals": {},
     "options": {
         "protocol": "mqtt://",
         "host": "your.ip.address.here",
         "port": 1883,
         "username": "",
         "password": "",
         "rootTopic": "pool",
         "retain": true,
         "qos": 0
        }
    }
 ```

Notes, change the following three items;
* “true” enables MQTT client in poolController.
* Host “IP” is the IP address of the MQTT broker ie. mcsMQTT,
* RootTopic “pool” is used to sort mqtt topics.


# PUT and MQTT Commands

NOTES – BE CAREFUL “ QUOTATION MARKS DO NOT COPY AND PASTE CORRECTLY
FROM WORD TO mcsMQTT !!!

RETYPE THE QUATION MARKS IN mcsMQTT

Homeseer mcsMQTT plugin download links:
* [HS3](http://mcsSprinklers.com/mcsMQTT_5_14_2_5.zip)
* [HS4](http://mcsSprinklers.com/HSPI_mcsMQTT_5_14_2_5.zip)


<table>
<thead>
<tr class="header">
<th>HS Device</th>
<th>MQTT Subscribed Topic</th>
<th>HS Device Published Topic</th>
<th>Published Payload Template</th>
<th>PUT</th>
</tr>
</thead>
<tbody>

<tr class="even">
<td><p>Pool</p>
<p>1</p></td>
<td><p>pool/state/circuits/6/pool:isOn</p>
<p>Payload off=0;off VSP</p>
<p>Payload on=1;on VSP</p></th>
<td>pool/state/circuits/setState</td>
<td>{“id”:6,”isOn”:”$$LABEL:”}</td>
<td>PUT /state/circuit/setState {“id”:6,”state”:true}</td>


</tr>


<tr class="odd">
<td><p>Pool Heat Mode</p>
<p>2</p></td>
<td><p>pool/state/temps/bodies/1/pool/heatMode:heatMode:desc</p>
<p>Gas Heater VSP values</p>
<p>Off=1;Off</p>
<p>Heater=2;Enable</p>
<p><img src="https://tagyoureit.github.io/nodejs-poolController/images/homeseer_image1.JPG?raw=true" width=125></p>
<p><img src="https://tagyoureit.github.io/nodejs-poolController/images/homeseer_image2.JPG?raw=true" width=125></p>
<p>Solar VSP values</p>
<p>Off=1;Off</p>
<p>Heater=3;Enable</p></td>
<td>pool/state/body/heatMode</td>
<td>{“id”:1, “heatMode”:$$VALUE:}</td>
<td>PUT /state/body/heatMode {“id”:1,”mode”:1}</td>
</tr>
<tr class="even">
<td><p>Spa Heat Mode</p>
<p>3</p></td>
<td><p>pool/state/temps/bodies/2/spa/heatMode:heatMode:desc</p>
<p>Gas Heater VSP values</p>
<p>Off=1;Off</p>
<p>Heater=2;Enable</p>
<p><img src="https://tagyoureit.github.io/nodejs-poolController/images/homeseer_image1.JPG?raw=true" width=125></p>
<p><img src="https://tagyoureit.github.io/nodejs-poolController/images/homeseer_image2.JPG?raw=true" width=125></p>
<p>Solar VSP values</p>
<p>Off=1;Off</p>
<p>Heater=3;Enable</p></td>
<td>pool/state/body/heatMode</td>
<td>{“id”:2,”heatMode”:$$VALUE:}</td>
<td>PUT /state/body/heatMode {“id”:2,”mode”:1}</td>
</tr>
<tr class="odd">
<td><p>Air Temp</p>
<p>4</p></td>
<td>pool/state/temps/air:temp</td>
<td>Display Only</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Pool Temp</p>
<p>5</p></td>
<td>pool/state/temps/bodies/1/pool/temp:temp</td>
<td>Display only</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Spa Temp</p>
<p>6</p></td>
<td>pool/state/temps/bodies/2/spa/temp:temp</td>
<td>Display only</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Pool Setpoint</p>
<p>7</p></td>
<td>pool/state/temps/bodies/1/pool/setPoint:setPoint</td>
<td>pool/state/body/setPoint</td>
<td>{“id”:1,”setPoint”:$$VALUE:}</td>
<td>PUT /state/body/setPoint {“id”:1,”setPoint”:76}</td>
</tr>
<tr class="odd">
<td><p>Spa Setpoint</p>
<p>8</p></td>
<td>pool/state/temps/bodies/2/spa/setPoint:setPoint</td>
<td>pool/state/body/setPoint</td>
<td>{“id”:2,”setPoint”:$$VALUE:}</td>
<td>PUT /state/body/setPoint {“id”:2,”setPoint”:71}</td>
</tr>
<tr class="even">
<td><p>Heat Status Pool</p>
<p>9</p></td>
<td>pool/state/temps/bodies/1/pool/heatStatus:heatStatus:desc</td>
<td>Display only</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Heat Status Spa</p>
<p>9.1</p></td>
<td>pool/state/temps/bodies/2/spa/heatStatus:heatStatus:desc</td>
<td>Display only</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Spa</p>
<p>10</p></td>
<td>pool/state/circuits/1/spa:isOn</td>
<td>pool/state/circuits/setState</td>
<td>{“id”:1,”isOn”:”$$LABEL:”}</td>
<td>PUT /state/circuit/setState {“id”:1,”state”:true}</td>
</tr>
<tr class="odd">
<td><p>Aux 1</p>
<p>11</p></td>
<td>pool/state/circuits/2/aux1:isOn</td>
<td>pool/state/circuits/setState</td>
<td>{“id”:2,”isOn”:”$$LABEL:”}</td>
<td>PUT /state/circuit/setState {“id”:2,”state”:true}</td>
</tr>
<tr class="even">
<td><p>Aux 2</p>
<p>12</p></td>
<td>pool/state/circuits/3/aux2:isOn</td>
<td>pool/state/circuits/setState</td>
<td>{“id”:3,”isOn”:”$$LABEL:”}</td>
<td>PUT /state/circuit/setState {“id”:3,”state”:true}</td>
</tr>
<tr class="odd">
<td><p>Aux 3</p>
<p>13</p></td>
<td>pool/state/circuits/4/aux3:isOn</td>
<td>pool/state/circuits/setState</td>
<td>{“id”:4,”isOn”:”$$LABEL:”}</td>
<td>PUT /state/circuit/setState {“id”:4,”state”:true}</td>
</tr>
<tr class="even">
<td><p>Aux 4</p>
<p>14</p></td>
<td>pool/state/circuits/5/aux4:isOn</td>
<td>pool/state/circuits/setState</td>
<td>{“id”:5,”isOn”:”$$LABEL:”}</td>
<td>PUT /state/circuit/setState {“id”:5,”state”:true}</td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Aux 5</p>
<p>15</p></td>
<td>pool/state/circuits/7/aux5:isOn</td>
<td>pool/state/circuits/setState</td>
<td>{“id”:7, “isOn”:”$$LABEL:”}</td>
<td>PUT /state/circuit/setState {“id”:7,”state”:true}</td>
</tr>
<tr class="odd">
<td><p>Aux6</p>
<p>16</p></td>
<td>pool/state/circuits/8/aux6:isOn</td>
<td>pool/state/circuits/setState</td>
<td>{“id”:8,”isOn”:”$$LABEL:”}</td>
<td>PUT /state/circuit/setState {“id”:8,”state”:true}</td>
</tr>
<tr class="even">
<td><p>Aux7</p>
<p>17</p></td>
<td>pool/state/circuits/9/aux7:isOn</td>
<td>pool/state/circuits/setState</td>
<td>{“id”:9,”isOn”:”$$LABEL:”}</td>
<td>PUT /state/circuit/setState {“id”:9,”state”:true}</td>
</tr>
<tr class="odd">
<td></td>
<td>New Equipment - IntelliCenter</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Aux 8</p>
<p>Intellicenter</p></td>
<td>pool/state/circuits/10/aux8:isOn</td>
<td>pool/state/circuits/setState</td>
<td>{"id":10,"isOn":"$$LABEL:"}</td>
<td></td>
</tr>
<tr class="odd">
<td><p>Aux 9</p>
<p>Intellicenter</p></td>
<td>pool/state/circuits/11/aux9:isOn</td>
<td>pool/state/circuits/setState</td>
<td>{“id”:11,”isOn”:”$$LABEL:”}</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td>New Equipment - IntelliCenter</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Feature 1</p>
<p>Intellicenter</p></td>
<td>pool/state/features/129/feature1:isOn</td>
<td>pool/state/features/setState</td>
<td>{"id":129,"isOn":"$$LABEL:"}</td>
<td></td>
</tr>
<tr class="even">
<td><p>Feature 2</p>
<p>Intellicenter</p></td>
<td>pool/state/features/130/feature2:isOn</td>
<td>pool/state/features/setState</td>
<td>{"id":130,"isOn":"$$LABEL:"}</td>
<td></td>
</tr>
<tr class="odd">
<td><p>Feature 3</p>
<p>Intellicenter</p></td>
<td>pool/state/features/131/feature3:isOn</td>
<td>pool/state/features/setState</td>
<td>{"id":131,"isOn":"$$LABEL:"}</td>
<td></td>
</tr>
<tr class="even">
<td><p>Feature 4</p>
<p>Intellicenter</p></td>
<td>pool/state/features/132/feature4:isOn</td>
<td>pool/state/features/setState</td>
<td>{"id":132,"isOn":"$$LABEL:"}</td>
<td></td>
</tr>
<tr class="odd">
<td><p>Feature 5</p>
<p>Intellicenter</p></td>
<td>pool/state/features/133/feature5:isOn</td>
<td>pool/state/features/setState</td>
<td>{"id":133,"isOn":"$$LABEL:"}</td>
<td></td>
</tr>
<tr class="even">
<td><p>Feature 6</p>
<p>Intellicenter</p></td>
<td>pool/state/features/134/feature6:isOn</td>
<td>pool/state/features/setState</td>
<td>{"id":134,"isOn":"$$LABEL:"}</td>
<td></td>
</tr>
<tr class="odd">
<td><p>Feature 7</p>
<p>Intellicenter</p></td>
<td>pool/state/features/135/feature7:isOn</td>
<td>pool/state/features/setState</td>
<td>{"id":135,"isOn":"$$LABEL:"}</td>
<td></td>
</tr>
<tr class="even">
<td><p>Feature 8</p>
<p>Intellicenter</p></td>
<td>pool/state/features/136/feature8:isOn</td>
<td>pool/state/features/setState</td>
<td>{"id":136,"isOn":"$$LABEL:"}</td>
<td></td>
</tr>
<tr class="odd">
<td><p>Feature 9</p>
<p>Intellicenter</p></td>
<td>pool/state/features/137/feature9:isOn</td>
<td>pool/state/features/setState</td>
<td>{"id":137,"isOn":"$$LABEL:"}</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td>Original Equipment - EasyTouch</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Feature 1</p>
<p>EasyTouch</p>
<p>18</p></td>
<td>pool/state/features/11/feature1:isOn</td>
<td>pool/state/features/setState</td>
<td>{“id”:11,”isOn”:”$$LABEL:”}</td>
<td>PUT /state/circuit/setState {“id”:11,”state”:true}</td>
</tr>
<tr class="even">
<td><p>Feature 2</p>
<p>19</p></td>
<td>pool/state/features/12/feature2:isOn</td>
<td>pool/state/features/setState</td>
<td>{“id”:12,”isOn”:”$$LABEL:”}</td>
<td>PUT /state/circuit/setState {“id”:12,”state”:true}</td>
</tr>
<tr class="odd">
<td><p>Feature 3</p>
<p>20</p></td>
<td>pool/state/features/13/feature3:isOn</td>
<td>pool/state/features/setState</td>
<td>{“id”:13,”isOn”:”$$LABEL:”}</td>
<td>PUT /state/circuit/setState {“id”:13,”state”:true}</td>
</tr>
<tr class="even">
<td><p>Feature 4</p>
<p>21</p></td>
<td>pool/state/features/14/feature4:isOn</td>
<td>pool/state/features/setState</td>
<td>{“id”:14,”isOn”:”$$LABEL:”}</td>
<td>PUT /state/circuit/setState {“id”:14,”state”:true}</td>
</tr>
<tr class="odd">
<td><p>Feature 5</p>
<p>22</p></td>
<td>pool/state/features/15/feature5:isOn</td>
<td>pool/state/features/setState</td>
<td>{“id”:15, “isOn”:”$$LABEL:”}</td>
<td>PUT /state/circuit/setState {“id”:15,”state”:true}</td>
</tr>
<tr class="even">
<td><p>Feature 6</p>
<p>23</p></td>
<td>pool/state/features/16/feature6:isOn</td>
<td>pool/state/features/setState</td>
<td>{“id”:16,”isOn”:”$$LABEL:”}</td>
<td>PUT /state/circuit/setState {“id”:16,”state”:true}</td>
</tr>
<tr class="odd">
<td><p>Feature 7</p>
<p>24</p></td>
<td>pool/state/features/17/feature7:isOn</td>
<td>pool/state/features/setState</td>
<td>{“id”:17,”isOn”:”$$LABEL:”}</td>
<td>PUT /state/circuit/setState {“id”:17,”state”:true}</td>
</tr>
<tr class="even">
<td><p>Feature 8</p>
<p>25</p></td>
<td>pool/state/features/18/feature8:isOn</td>
<td>pool/state/features/setState</td>
<td>{“id”:18,”isOn”:”$$LABEL:”}</td>
<td>PUT /state/circuit/setState {“id”:18,”state”:true}</td>
</tr>
<tr class="odd">
<td><p>Aux Extra</p>
<p>26</p></td>
<td>pool/state/features/20/auxextra:isOn</td>
<td>pool/state/features/setState</td>
<td>{“id”:20,”isOn”:”$$LABEL:”}</td>
<td>PUT /state/circuit/setState {“id”:20,”state”:true}</td>
</tr>
<tr class="even">
<td><p>Salt Level</p>
<p>27</p></td>
<td>pool/state/chlorinators/1/intellichlor--40/saltLevel:saltLevel</td>
<td>Display only</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>PH Level</p>
<p>28</p></td>
<td><p>EasyTouch</p>
<p>pool/state/chemControllers/1/chemcontroller1/alarms/ph:level</p>
<p>IntelliCenter</p>
<p>pool/state/chemControllers/1/intellichem1/pHLevel:pHLevel</p></td>
<td>Display only</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>ORP Level</p>
<p>29</p></td>
<td><p>EasyTouch</p>
<p>pool/state/chemControllers/1/chemcontroller1/alarms/orp:level</p>
<p>IntelliCenter</p>
<p>pool/state/chemControllers/1/intellichem1/orpLevel:orpLevel</p></td>
<td>Display only</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>PH Setpoint</p>
<p>EasyTouch</p>
<p>30</p></td>
<td>pool/state/chemControllers/1/chemcontroller1/alarms/ph:setpoint</td>
<td>pool/state/chemController</td>
<td>{"id":1,"ph":{"setpoint":$$VALUE:}</td>
<td>PUT /state/chemController {“id”:1,”ph”:{“setpoint”:7.5},”orp”:{“setpoint”:720},”alkalinity”:25,”calciumHardness”:25,”cyanuricAcid”:0,”saturationIndex”:”-1.0”}</td>
</tr>
<tr class="even">
<td><p>PH setpoint</p>
<p>IntelliCenter</p></td>
<td><p>pool/state/chemControllers/1/intellichem1/ph/setpoint</p>
<p>or</p>
<p>pool/state/chemControllers/1/intellichem1/pHSetpoint:pHSetpoint</p></td>
<td>pool/state/chemController</td>
<td>{"id":1,"ph":{"setpoint":$$VALUE:}</td>
<td></td>
</tr>
<tr class="odd">
<td><p>Orp setpoint</p>
<p>31</p></td>
<td><p>EasyTouch</p>
<p>pool/state/chemControllers/1/chemcontroller1/alarms/orp:setpoint</p>
<p>IntelliCenter</p>
<p>pool/state/chemControllers/1/intellichem1/orp/setpoint</p>
<p>or</p>
<p>pool/state/chemControllers/1/intellichem1/orpSetpoint:orpSetpoint</p></td>
<td>pool/state/chemController</td>
<td>{"id":1,"orp":{"setpoint":$$VALUE:}</td>
<td>PUT /state/chemController {“id”:1,”ph”:{“setpoint”:7.4},”orp”:{“setpoint”:730},” alkalinity”:25,”calciumHardness”:25,”cyanuricAcid”:0,”saturationIndex”:”-1.0”}</td>
</tr>
<tr class="even">
<td><p>Chlorinator</p>
<p>Pool</p>
<p>Setpoint</p>
<p>32</p></td>
<td>pool/state/chlorinators/1/intellichlor--40/poolSetpoint:poolSetpoint</td>
<td>pool/state/chlorinator</td>
<td>{"id":1,"poolSetpoint":$$VALUE:}</td>
<td>PUT /state/chlorinator/poolSetpoint {“id”:1,”setPoint”:95}</td>
</tr>
<tr class="odd">
<td><p>Chlorinator Spa Setpoint</p>
<p>33</p></td>
<td>pool/state/chlorinators/1/intellichlor--40/spaSetpoint:spaSetpoint</td>
<td>pool/state/chlorinator</td>
<td>{"id":1,"spaSetpoint":$$VALUE:}</td>
<td>PUT /state/chlorinator/spaSetpoint {“id”:1,”setPoint”:7}</td>
</tr>
<tr class="even">
<td><p>Chlorinator</p>
<p>Current</p>
<p>Output</p>
<p>34</p></td>
<td>pool/state/chlorinators/1/intellichlor--40/currentOutput:currentOutput</td>
<td>Display only</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Chlorinator</p>
<p>SuperChlor</p>
<p>35</p></td>
<td>pool/state/chlorinators/1/intellichlor--40/superChlor:superChlor</td>
<td>pool/state/chlorinator</td>
<td>{"id":1,"superChlorinate":$$VALUE:}</td>
<td>PUT /state/chlorinator/superChlorinate {“id”:1,”superChlorinate”:true}</td>
</tr>
<tr class="even">
<td><p>Chlorinator</p>
<p>Super</p>
<p>ChlorHours</p>
<p>36</p></td>
<td>pool/state/chlorinators/1/intellichlor--40/superChlorHours:superChlorHours</td>
<td><p>pool/state/chlorinator</p>
<p>or</p>
<p>pool/config/chlorinator</p></td>
<td>{"id":1,"superChlorHours":$$VALUE:}</td>
<td>PUT /state/chlorinator/superChlorHours {“id”:1,”hours”:2}</td>
</tr>
<tr class="odd">
<td><p>Intellibrite</p>
<p>Themes</p>
<p>37</p></td>
<td><p>EasyTouch</p>
<p>pool/state/lightgroups/192/intellibrite/lightingTheme:lightingTheme:name</p>
<p>Payload off=0;off VSP<br />
Payload on=1;on VSP<br />
Payload thumper=208;thumper VSP<br />
Payload hold=209;hold VSP<br />
Payload reset=210;reset VSP<br />
Payload mode=211;mode VSP<br />
Payload colorsync=128;colorsync VSP<br />
Payload colorswim=144;colorswim VSP<br />
Payload unknown=254;unknown VSP<br />
Payload colorset=160;colorset VSP<br />
Payload party=177;party VSP<br />
Payload romance=178;romance VSP<br />
Payload carribean=179;carribean VSP<br />
Payload american=180;american VSP<br />
Payload sunset=181;sunset VSP<br />
Payload royal=182;royal VSP<br />
Payload save=190;save VSP<br />
Payload recall=191;recall VSP<br />
Payload blue=193;blue VSP<br />
Payload green=194;green VSP<br />
Payload red=195;red VSP<br />
Payload white=196;white VSP<br />
Payload magenta=197;magenta VSP<br />
Payload none=198;none VSP</p>
<p>IntelliCenter</p>
<p>pool/state/circuits/5/poollight/lightingTheme:lightingTheme:desc</p>
<p>White = 0</p>
<p>Green = 1</p>
<p>Blue = 2</p>
<p>Magenta = 3</p>
<p>Red = 4</p>
<p>Sam mode = 5</p>
<p>Party = 6</p>
<p>Romance = 7</p>
<p>Carribean = 8</p>
<p>American = 9</p>
<p>Sunset = 10</p>
<p>Royal = 11</p></td>
<td>pool/state/circuit/setTheme</td>
<td><p>EasyTouch</p>
<p>{“id”:192,”theme”:$$VALUE:}</p>
<p>IntelliCenter</p>
<p>{“id”:5,”theme”:$$VALUE:}</p></td>
<td><p>EasyTouch</p>
<p>PUT /state/circuit/setTheme {“id”:192,”theme”:128}</p>
<p>IntelliCenter</p>
<p>PUT /state/circuit/setTheme {"id":5,"theme":2}</p></td>
</tr>
<tr class="even">
<td><p>Pump</p>
<p>Watts</p>
<p>38</p></td>
<td><p>EasyTouch</p>
<p>pool/state/pumps/1/intelliflovs/watts:watts</p>
<p>IntelliCenter</p>
<p>pool/state/pumps/1/vs/watts:watts</p></td>
<td>Display only</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Pump</p>
<p>RPM</p>
<p>39</p></td>
<td><p>EasyTouch</p>
<p>pool/state/pumps/1/intelliflovs/rpm:rpm</p>
<p>IntelliCenter</p>
<p>pool/state/pumps/1/vs/rpm:rpm</p></td>
<td>Display only</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
