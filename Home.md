# Welcome to the nodejs-poolController wiki

## This is your source for all things njsPC.  

<img src="https://tagyoureit.github.io/nodejs-poolController/images/v6/clients/dashPanel.png?raw=true" height="350">

## Quick Start
* [Quick Start](https://github.com/tagyoureit/nodejs-poolController/wiki/Quick-Start-Guide)

## Projects and Github Homepages
* [nodejs-poolController](https://github.com/tagyoureit/nodejs-poolController) - this app.  The core interface and Nixie
* [Relay Equipment Manager](https://github.com/rstrouse/relayEquipmentManager) - REM. Control valves, heaters, relays, lights via your own hardware (Works standalone or with DIY Standalone pool controller and Nixie)
* [dashPanel](https://github.com/rstrouse/nodejs-poolController-dashPanel) - web based interface

# Troubleshooting
- [How to capture all packets for issue resolution](How-to-capture-all-packets-for-issue-resolution)
    1. [In dashPanel](How-to-capture-all-packets-for-issue-resolution#-dashpanel)
    1. [Via API](How-to-capture-all-packets-for-issue-resolution#api-method)
    1. [Command Line](How-to-capture-all-packets-for-issue-resolution#command-line)
- [MessageManager](https://github.com/rstrouse/nodejs-poolController-dashPanel/wiki/Message-Manager) - Snoop on RS485 traffic
# Setup and configuration
- [Raspberry Pi Setup and Configuration (by gw8674)](https://github.com/rstrouse/nodejs-poolController-dashPanel/wiki/nodejs-poolController-dashPanel-setup-and-configuration-on-a-Raspberry-Pi-for-the-novice)
- [RS485 Adapter Details](RS-485-Adapter-Details)
- [Elfin EW11 RS485‐WiFi setup](Elfin EW11 RS485‐WiFi setup)
- - [Elfin EW11 RS485‐WiFi setup](https://github.com/tagyoureit/nodejs-poolController/wiki/Elfin-EW11-RS485%E2%80%90WiFi-setup)
- [Socat](Socat) - Use an RS485 adapter on one computer and send the packets to another computer
- [Automatically start at boot (PM2 and Systemd)](https://github.com/tagyoureit/nodejs-poolController/wiki/Automatically-start-at-boot---PM2-&-Systemd)
- [Docker](wiki/Docker)

# Direct Pool Control Interfaces
- [DIY Standalone Nixie Pool Controller](DIY-Standalone-Nixie-Pool-Controller) -   So you want to assemble a pool controller from scratch parts...
- [Nixie Controller Setup](Nixie-Controller-Setup) - Configure hardware not controlled by a Pentair OCP

# Integrations
- [Bindings Integration](Bindings-Integrations)
    1. [SmartThings/Hubitat](Bindings-Integrations#smartthingshubitat)
    1. [Vera](Bindings-Integrations#vera)
    1. [Valve Relays](Bindings-Integrations#valve-relays)
    1. [HTTP](Bindings-Integrations#http-bindings)
    1. [Influx (1.8 & 2.0)](Bindings-Integrations#influx)
    1. [MQTT](Bindings-Integrations#mqtt)
    1. [Customize the bindings](Bindings-Integrations#customize-the-bindings)
- [Home Assistant](Home-Assistant-Setup-Instructions)
- [Homeseer](Homeseer-Setup-Instructions)



# API and Data Structures
## API
- [Swagger API Implementation](https://tagyoureit.github.io/nodejs-poolcontroller-api/)

## Data storage structures
- [Data Structures](Data-Structures) - poolState, poolConfig and emit objects
    

## Packets (for *Touch, not complete)

Note: Most of these are incomplete compared to the code, and are only for *Touch (not IntelliCenter).
- [Addresses](Addresses) Address number for source/destination of messages
- [Config](Configuration) messages
  1.  [Initial Request](Configuration/#initial-request)
  1.  [Custom Names](Configuration/#custom-names-1-10)
  1.  [Circuit Names](Configuration/#circuit-names)
  1.  [Schedules](Configuration/#schedules)
  1.  [Heat Set Point](Configuration/#heat-set-point)
- [Circuit Names](Circuit-Names) and functions
- [Broadcast](Broadcast) - This page - messages  
  1. [Equipment/Status](Broadcast/#equipment-status) 
  2. [Time/Clock](Broadcast/#time-clock-broadcast) 
  3. [Temp/Heat](Broadcast/#temperature-heat)
- [Pump](pumps) messages 
  1.  [Pump Status Messages](pumps/#pump-status-message)
- [Chlorinator](Chlorinator)