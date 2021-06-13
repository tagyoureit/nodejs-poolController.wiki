# These instructions are no longer valid.  Please see [Nixie Controller Setup](https://github.com/tagyoureit/nodejs-poolController/wiki/Nixie-Controller-Setup)

~~This page will show you how to get up and running with v6 and virtual (stand-alone) pumps.~~

# ~~What is this?~~

If you have pumps that are not connected to an IntelliTouch, EasyTouch or IntelliCenter you can control them directly via this app.  

# ~~Stand alone pumps~~
I have a stand alone pump (or pumps).  How do I control it?  You need an [RS-485 communications cable](https://www.amazon.com/Pentair-350122-Communication-Plumbing-50-Feet/dp/B0087N4TUY).  

# ~~IntelliCom~~
IntelliCom was supported in v5.3 but it isn't supported in v6.  IntelliCom takes up to 4 physical relays and then connects to a pump via an RS-485.  The IntelliCom interface is limited to 4 speeds and saves/runs programs on the pump.  

### Am I screwed?
No!  If you have a small screwdriver I will make your life much easier.  All you need to do is remove IntelliCom from your RS-485 bus.  You will already have RS-485 coming out of your pump and you simply need to connect it to your [RS-485 adapter](https://github.com/tagyoureit/nodejs-poolController/wiki/RS-485-Adapter-Details).  Now you can proceed and use this app.

### I don't want to remove my Intellicom! or I'm too scared to use a screwdriver!
Ok, then.  Stay on v5.3. 

# ~~Instructions~~
1. Install this app.
1. Install the [webClient](https://github.com/tagyoureit/nodejs-poolcontroller-webClient).
1. Start the app.
1. ~~Make tons of changes in config.json.~~ This was only in v5.3.  Everything is now through the UI.
1. Follow below directions for configuration in the client.

## ~~Details~~
When you start the nodejs-poolController app it will wait for 7.5s to see if it is connected to a Pentair controller.  When it does not find one, it will begin searching for a chlorinator and pumps.  It does this by trying to set the control panel to remote and asking for a status.  If it finds a pump, it will be tagged as a virtual pump of type "none".  

# ~~Client configuration~~
The app/client are setup to mimic how a real controller works.  You can have multiple features and assign them to different pumps.

## ~~Setup Features~~
Features are assigned different pump speeds, below.  If you are dying to get started, skip this step and use the sole "Pool" circuit for your pump.

<img src="https://tagyoureit.github.io/nodejs-poolController/images/Circuits/FeaturesEmpty.jpeg" width="400px">

On the Features panel, click the `Edit` button.

<img src="https://tagyoureit.github.io/nodejs-poolController/images/Circuits/FeatureList.jpeg" width="400px">

You will see an empty list that you can edit.  Click on any name to edit it and add the feature.

<img src="https://tagyoureit.github.io/nodejs-poolController/images/Circuits/FeatureRename.jpeg" width="400px">

Click `Close` or hit the `X` in the upper right corner.

# ~~Setup Pumps~~

Each pump that is discovered on the RS-485 bus will be shown here.

<img src="https://tagyoureit.github.io/nodejs-poolController/images/Pumps/NoPumps.jpeg" width="400px">

Click `Edit`.  Select your pump type.  (Note - Only VS pumps have been tested; VF/VSF should also work.)

<img src="https://tagyoureit.github.io/nodejs-poolController/images/Pumps/PumpConfigTabs.jpeg" width="400px">

<img src="https://tagyoureit.github.io/nodejs-poolController/images/Pumps/PumpConfigSelectType.jpeg" width="400px">

Then select a circuit that you want assigned to this pump.

<img src="https://tagyoureit.github.io/nodejs-poolController/images/Pumps/PumpConfigSelectCircuit.jpeg" width="400px">

A slider will allow you to select the speed for this Circuit/Feature.  (2nd pump shown here.)

<img src="https://tagyoureit.github.io/nodejs-poolController/images/Pumps/PumpConfigSelectCircuitPump2.jpeg" width="400px">

# ~~Run the pump(s)~~
Turn on the circuit or feature that you want to run.

<img src="https://tagyoureit.github.io/nodejs-poolController/images/Pumps/PumpRunPool.jpeg" width="400px">

<img src="https://tagyoureit.github.io/nodejs-poolController/images/Pumps/PumpRunMultipleCircuits.jpeg" width="400px">


# FAQ
* Why can we not set the pump to work with circuits?
  In Pentair-land, circuits are linked to physical electrical circuit breakers that turn things on/off by sending electricity to them.  Features are logical switches that control different, um, features.  Since we aren't dealing with electricity we don't set circuits.

* What configurations has this been tested with?
  1. A single VS pump
  2. Two VS pumps
  (If you have a different configuration that works, please let me know and it will be added here.)

* What happens if I turn on multiple features on the same pump?
  The pump will run at the max speed of all features that are turned on.