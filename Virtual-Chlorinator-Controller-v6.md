# These instructions are no longer valid.  Please see [Nixie Controller Setup](https://github.com/tagyoureit/nodejs-poolController/wiki/Nixie-Controller-Setup)

~~This page will show you how to get up and running with v6 and a virtual (stand-alone) chlorinator.~~

# ~~What is this?~~

~~If you have a chlorinator that is not connected to an IntelliTouch, EasyTouch or IntelliCenter you can control them directly via this app.~~

# ~~Stand alone chlorinator~~
~~I have a stand alone chlorinator.  How do I control it?  You need to wire up the chlorinator via RS-485 to a [RS-485 adapter](https://github.com/tagyoureit/nodejs-poolController/wiki/RS-485-Adapter-Details).~~


# ~~Instructions~~
1. Install this app.
1. Install the [webClient](https://github.com/tagyoureit/nodejs-poolcontroller-webClient).
1. Start the app.
1. ~~Make tons of changes in config.json.~~ This was only in v5.3.  Everything is now through the UI.
1. Follow below directions for configuration in the client.

## ~~Details~~
When you start the nodejs-poolController app it will wait for 7.5s to see if it is connected to a Pentair controller.  It it does not find one it will try to search for a chlorinator and pumps.  It does this by trying to ping the chlorinator.  If it finds one, it will add it as a virtual controller.  

If you have Pentair system and a chlorinator, but the chlorinator is not connected to the control panel then see below.

# ~~Client configuration~~
This part is easy.  If the chlorinator was already discovered it should appear below.  If not, click the search button.

<img src="https://tagyoureit.github.io/nodejs-poolController/images/Chlorinator/NoChlor.jpeg" width="400px">

If no chlorinator is found, make sure that it is powered on.  You may need your pool to be running to ensure the chlorinator has power.

When the chlorinator is found, the page will show the chlorinator information.

<img src="https://tagyoureit.github.io/nodejs-poolController/images/Chlorinator/ChlorOff.jpeg" width="400px">

Click the `Off` button to set on output %.  (Note: 0% will be treated as off.)

<img src="https://tagyoureit.github.io/nodejs-poolController/images/Chlorinator/ChlorSet.jpeg" width="400px">

When the chlorinator pool set point is set the app will control the chlorinator.

<img src="https://tagyoureit.github.io/nodejs-poolController/images/Chlorinator/ChlorRunning.jpeg" width="400px">


# FAQ
* Why does the pool circuit need to be on?
  Removed this requirement.

* Can I set my chlorinator to Super Chlorinate?
  Just set it to 100%.  It's the same thing.~~
