# DIY REM Chem Controller
So you have set up njsPC and dashPanel but now want to manage your water chemistry.  The REM Chem controller is a fully functional chemistry controller that interfaces with sensors to manage the pH and ORP of your water.  This guide is written to give you some ideas regarding equipment and setup and follows the equipment and setup that I have been using on my own pool.

## Anatomy of a Chemistry Controller
There are two primary chemicals that are used to maintain the water balance for your pool water.  These include muriatic acid and chlorine.  When these two chemicals are in the correct proportions the management of your pool becomes a whole lot easier.  While these are not the only two chemicals used for maintaining healthy pool water, they are the ones that require the most attention.  Having a system that automates the testing and management of these tasks really shortens the pool maintenance requirement.

The pH of your water is important for a couple of reasons.  First, if you find scale forming on your tile this is a sign that your Calcite Saturation Index (CSI) is high or has been high at some point.  Unfortunately, a constant yo-yo of dosing acid to keep the pH levels in check takes more effort than I am willing to undertake.  So a system that tests the pH many times a minute and doses acid to counteract the increase in pH, does a very good job at managing the CSI of your pool water.

Another reason for maintaining your pH is that sanitation is more effective at lower pH levels.  If you have a plaster pool it is common for the pH to rise each day and unless kept in check it will rise high enough to make sanitation more difficult.  While there are differing opinions on this, I have witnessed the changes that occur when the pH changes in my pool.

While you may be familiar with free chlorine and total chlorine measurements as a pool owner, as of this writing there are no reliable and cost effective probes out there to measure these values.  This is primarily due to the way they are measured.  To measure free chlorine a know quantity of reagent chemical is added to a known quantity water which causes a color change by reacting with the free chlorine.  The number of drops determines the amount of free chlorine in the sample.  Then to get the combined chlorine another reagent is used and the drops are counted.

Now there have been developments using amperometric sensors.  These do not use reagents to perform the testing but they are very expensive and the ones that I have read about require a lot of maintenance and calibration.  Perhaps in the future we may be able to measure a free chlorine level reliably and inexpensively but that is not the case today.  Measurement will require some advanced free chlorine sensor that is accurate, low maintenance, and economical.  When that day comes I am sure REM Chem will include it in it monitoring and management.

So our measure of sanitation is Oxidation Reduction Potential (ORP).  This differs from determining the level of sanitation using a chlorine measurement in that it does not measure the chlorine levels found in the pool.  It measures the ability of your sanitizer (chlorine) to oxidize the baddies in the water.  While there are many out there that discount the ability to manage sanitation levels via ORP, you can get to know your pool with ORP and know where the ORP level should reside to keep your water clean and clear.  In some respects it is a better measure since the existence of chlorine does not necessarily indicate that it is capable of breaking down any infectious swill in the water.

A chemistry controller typically contains two main components flow cell that contains sensor probes, and a dosing mechanism that dispenses chemicals.  Each of these components work together to test the water and add the appropriate amount of each chemical to maintain a setpoint.  In this document we will go through each of these items and how they are assembled to build your own chemistry controller.

## Flow Cells
A flow cell is a piece of equipment that is used to move water past your chemistry sensor probes.  It is installed with an inlet and an outlet that ensures the probes always stay wet and are reading a representative sample of your water.

There are a number pre-made flow cells out there.  While you could certainly build your own from PVC there are advantages to using one of the pre-built ones out there.  For my purposes I bought an IPS Flow Cell assembly.  This came complete with a flow switch that is integrated into the REM Chem software to ensure chemicals are not dosed when there is no detected flow.  This is also the same cell that is used for some models the Globe and Rola-Chem controllers.

It also came with two probe ports which I installed a pH and ORP sensor from Atlas Scientific into.  However, the threaded port holes were only 1/2" NPT and the probes were 3/4" NPT.  After carefully drilling and running a tap into the holes this problem was easily overcome.  I mounted this to the back of my IntelliCenter load center.  While a convenient location for the flow cell it was also very good for protecting against freeze conditions.  I simply put a contractor bag over the whole assembly and the transformer inside the load center keeps the flow cell and the probes several degrees warmer than the surrounding air.

![image](https://user-images.githubusercontent.com/47839015/149591970-e380f358-3853-40c4-be5d-d1686bc8e8a3.png)

Equipment/Materials Used:
* IPS Complete Flow Cell
* 3/8" Tubing
* (2) 3/8" John Guest NPT elbows
* 24-2awg PVC jacketed wire

Plumbing the flow cell is a matter of finding a place in your plumbing that will provide consistent flow between the inlet and the outlet on the flow cell.  For me, I simply drilled an tapped the pipe before my gas heater for the inlet and after the gas heater for the outlet connection.  Then I threaded the John Guest elbow fittings into the pipe using the hole I tapped and connected the flow cell to the fittings using 3/8" tubing.  It is remarkably effective and very easy to do because there is no need to cut the pipe and insert additional fittings.
![image](https://user-images.githubusercontent.com/47839015/149597649-cf014bb6-c8db-47d6-8a3f-d7ac7c68461a.png)

The flow switch is connected to a GPIO pin on the Raspberry Pi using 24awg wire in the same manner you would connect a push button to a Raspberry Pi.  However, if you are already using a Sequent Mega-BAS on your pi simply configure one of the inputs as a dry contact and connect it up there.

## Sensors
For reading pH and/or ORP you will need some sensors.  I used the industrial line of sensors from Atlas Scientific as well as their embedded EZO circuits.  These are remarkably easy to set up and there is direct software support for them in REM.  I also purchased a WhiteBox Labs Tentacle T3 hat for the Raspberry Pi that simply sits on top of the Pi and provides connections for all three sensors provided by the industrial pH and ORP probes.

Equipment/Materials Used:
* WhiteBox Labs T3 Hat for Raspberry Pi
* Atlas Scientific EZO-pH Circuit
* Atlas Scientific EZO-ORP Circuit
* Atlas Scientific EZO-RTD Circuit
* Atlas Scientific Industrial pH Probe
* Atlas Scientific Industrial ORP Probe

First follow the instructions to switch all three of the EZO circuits to I2c mode using the instructions on the Atlas Scientific site.  You will find this information in the datasheet.  There is also a handy little USB circuit that they sell that simplifies this process.  Once you have done this then install the EZO-pH, EZO-ORP, and EZO-RTD circuits into the isolated carriers on the WhiteBox Labs T3 hat.

Next the Atlas Scientific Industrial probes do not come with connectors.  I installed SMA male connectors to the end of the probes and used bulkhead connectors on the bottom of my controller box to connect the probes.  Now if you want to be a masochist then you can use solder connectors but be aware the ground shielding on both of the probes are not tinned and will require some effort to get them to take any solder.  I proved it can be done but not without careful scraping of the individual strands on the braided coax shield and a bath of flux.  Do yourself a favor and simply use crimp connectors.

Once the Raspberry Pi is installed in the enclosure then you can simply use some pre-made SMA pigtails to connect the Whitebox Labs T3 to the bulkhead connectors.  Then simply thread the probes onto those connectors for a neat, clean, and professional installation.

The Atlas industrial pH probe has a built in temperature sensor.  The advantage to this is that the temperature calibration for pH is built right into the pH probe.  However, if you are using the Atlas Lab or Consumer grade probes you will need to set up a water temperature feed in the software to the probe.  This is simply a checkbox in dashPanel that will send the water temperature to the probe so that it can calculate a properly adjusted pH value.

## Acid Tank
For my acid tank I used the same tank and pump combination that is used by the Pentair IntelliChem and/or IntelliPh system.  This includes a tank mounted Stenner pump and an ingenious method for adding acid to the tank.  While the tank is only 3 1/4 gallons and there are plenty of 7 or even 15 gallon tanks out there, this tank typically lasts about 2 months before having to add acid now that I have managed to push my total alkalinity down to 60ppm.  When it was sitting at an impossible 200ppm I added acid to the tank every couple of weeks.

The acid tank came with all the fittings and tubing to install the acid injector.  But since I didn't like that the acid injector would be sticking out on my plumbing I decided to tap a 1/4" elbow into my plumbing about 12" before my IntelliChlor.  This makes the tubing sit parallel to the return pipe instead of vertical when the included check valve is installed.

Wiring of the acid pump is done by connecting a 24vdc power supply through a relay on the Raspberry Pi.  When there is a call for acid REM Chem will energize the pump for a calculate period of time to dispense the correct amount of acid to meet the calculated Acid demand.

Equipment/Materials Used:
* 1/4" male to female PVC elbow
* Pentair 522472 IntelliChem Tank Assembly w/Pump
* Sequent Relay








