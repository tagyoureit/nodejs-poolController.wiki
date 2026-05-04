Jump to [What are failed packets?](#failed-packets)

# This article goes into more detail on the RS-485 adapter that you need to run this code.  

## Step 1

Read the README carefully!  It mentions the need for a physical RS485 adapter as the [first line in the install instructions](https://github.com/tagyoureit/nodejs-poolController#installation-instructions) and goes into further detail [here](https://github.com/tagyoureit/nodejs-poolController#rs485-adapter).

## Step 2

Do you own an RS485 adapter?  This is different from a standard serial port adapter.

Here are some community recommended adapters:
* [Industrial RS 485](https://www.amazon.com/gp/product/B081MB6PN2/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)
* [GearMo Mini USB to RS485 / RS422 Adapter](https://www.amazon.com/gp/product/B005CPI0JQ/ref=ppx_yo_dt_b_asin_title_o06_s00?ie=UTF8&psc=1)
* [Moyina USB to RS485 Adapter](https://www.amazon.com/dp/B07SD65BVF/?coliid=I2ZXMUX22W8KIE&colid=151RLMN7IIZ9X&psc=1&ref_=lv_ov_lig_dp_it)
* [Elfin EW11 Rs485 -> Wifi adapter](https://www.amazon.com/External-Antenna-Interface-Ethernet-Converter/dp/B08G8LFFGN) &nbsp;&nbsp;&nbsp;&nbsp;   [setup info](Elfin-EW11-RS485%E2%80%90WiFi-setup)
## Step 3

You have your RS-485 adapter now, great!  Can you see when you browse devices (on Windows) or does it show up in the `/dev` directory on Mac/Linux? 
 
### Mac

Before you plug in the adapter, it will not be in `/dev`.

[[images/dev_dir_no_adapter.png]]

Then plug it in and you will see the adapter listed.  If it will show up as `ttyUSB0` for the JBTek.  Other adapters may have different names. 

[[images/dev_dir_with_adapter.png]]

If it doesn't show up when you insert it, you probably need to figure out what chip your USB adapter uses.
Two of the bigger ones are:

* CH340x: Drivers usually auto-install on Windows 10/11 and modern Linux. For Mac see https://sparks.gogo.co.nz/ch340.html
* FTDI: Drivers usually auto-install on Windows 10/11. For older systems see http://www.ftdichip.com/Drivers/VCP.htm

## Step 4

Connect the wires.  Once you see the driver listed in the /dev directory, you should connect the RS485 wires physically to your pool. Connect the DATA+ and DATA- either to your remote keypad, the Intellitouch itself, or to the protocol adapter of the Screenlogic Wireless.

There are only two possible ways to wire the DATA+ and DATA- wires.  To see if you are getting the proper communications from the bus, before you even try to run this program, run from your unix command line

### RasPi
If you aren't getting serial data after following the below Mac/Linux instructions, check your RasPi Config settings. 
1.  sudo raspi-config
1.  under interfacing options, serial, answer yes to enable the serial interface and no to disable the serial port shell.

### Mac/Linux

`od -x < /dev/ttyUSB0`  Of course, you'll need to change the address of your RS-485 adapter if it isn't the same as mine (here and in the code).  For example, `od -x < /dev/tty.usbserial-AIZ9PCX` is the name of the RS485 adapter that showed up in my screenshot above.

You'll know you have the wires right when the output of this command looks like (you should see multiple repetitions of ffa5ff):
```
0002240 0000 0000 0000 0000 0000 ff00 ffff ffff
0002260 **ffff 00ff a5ff** 0f0a 0210 161d 000c 0040
0002300 0000 0000 0300 4000 5004 2050 3c00 0039
0002320 0400 0000 597a 0d00 af03 00ff a5ff 100a
0002340 e722 0001 c901 ffff ffff ffff ffff ff00
```

This is the WRONG wiring (no ffa5ff present).
```
0001440 0000 0000 0000 0000 0000 0000 0000 6a01
0001460 e1d6 fbdf d3c5 fff3 ff7f ffff ffff f9ff
0001500 7fff 5ff7 bf5f 87ff ff8d f7ff ffff 4d0b
0001520 e5ff adf9 0000 0000 0000 0000 0100 d66a
0001540 dfe1 c5fb f3d3 7fff ffff ffff ffff fff9
```

### Windows

I recommending downloading [RealTerm](http://realterm.sourceforge.net/) as it worked easily for me the first time.  When you open it, make sure to have HEX selected as the output.

Connect the wires.  Once you see the driver listed in the /dev directory, you should connect the RS485 wires physically to your pool. Connect the DATA+ and DATA- either to your remote keypad, the Intellitouch itself, or to the protocol adapter of the Screenlogic Wireless.

There are only two possible ways to wire the DATA+ and DATA- wires.  To see if you are getting the proper communications from the bus, before you even try to run this program, run from your unix command line

### RasPi
If you aren't getting serial data after following the below Mac/Linux instructions, check your RasPi Config settings. 
1.  sudo raspi-config
1.  under interfacing options, serial, answer yes to enable the serial interface and no to disable the serial port shell.

### Mac/Linux

`od -x < /dev/ttyUSB0`  Of course, you'll need to change the address of your RS-485 adapter if it isn't the same as mine (here and in the code).  For example, `od -x < /dev/tty.usbserial-AIZ9PCX` is the name of the RS485 adapter that showed up in my screenshot above.

You'll know you have the wires right when the output of this command looks like (you should see multiple repetitions of ffa5ff):
```
0002240 0000 0000 0000 0000 0000 ff00 ffff ffff
0002260 **ffff 00ff a5ff** 0f0a 0210 161d 000c 0040
0002300 0000 0000 0300 4000 5004 2050 3c00 0039
0002320 0400 0000 597a 0d00 af03 00ff a5ff 100a
0002340 e722 0001 c901 ffff ffff ffff ffff ff00
```

This is the WRONG wiring (no ffa5ff present).
```
0001440 0000 0000 0000 0000 0000 0000 0000 6a01
0001460 e1d6 fbdf d3c5 fff3 ff7f ffff ffff f9ff
0001500 7fff 5ff7 bf5f 87ff ff8d f7ff ffff 4d0b
0001520 e5ff adf9 0000 0000 0000 0000 0100 d66a
0001540 dfe1 c5fb f3d3 7fff ffff ffff ffff fff9
```

### Windows

I recommending downloading [RealTerm](http://realterm.sourceforge.net/) as it worked easily for me the first time.  When you open it, make sure to have HEX selected as the output.

[[images/realterm1.png]]

And the port settings should be 9600 baud, no parity, 8 data bits, 1 stop bit, no flow control. If you have the wires connected correctly, you will see (red circle) the FF00FFA5 repeated a number of times.  If you don't see these, just reverse the wires on one end.

[[images/realterm2.png]]

## Step 5

Now that you have your RS485 adapter configured and verified in the operating system, update this in the Setup (gears) -> Controller -> RS485 port in dashPanel.  If you don't have dashPanel installed, stop njsPC and edit the following line in the `config.json` in the root directory.

...
"network": {
            "rs485Port": "/dev/ttyUSB0",
to match the port you see above.

## Step 6

Run the nodejs-poolController app and it should talk to your Pentair pool system.

<a name="failed-packets" />

# Failed packets

Failed packets are a normal part of RS-485 communications.  RS-485 communications (with all pool equipment) uses a single pair of data wires (D+/D-) and it is half-duplex.  This simply means that there is no "RTS" (Ready to send) signal and any piece of equipment can start talking at any time.  It's like getting on a conference call and everyone is talking at the same time.  Sometimes the equipment needs to say "sorry, your message came across garbled please say that again."  This is a collision and we track it as a failed message.

`Failed:{"bytesReceived":1622219,"success":65256,"failed":46,"bytesSent":744}`

In normal communications, collisions should be well below 5% and often below 1%.  In the example just above this is comms for an EasyTouch that has been running overnight.  

## When are failed packets an issue?

Failed packets are only an issue if they interfere with the normal functioning of the equipment.  Otherwise, don't worry about them.

## But my failure rate is above 5%!

First, look at the previous question.  Is it an issue?  

### Why is my failure rate so high?

There are usually only a few reasons why the failure rate is very high.  In order of likeliness:

1. You have some loose wires and there is a poor physical connection between devices
1. Your RS-485 adapter is on the fritz.  Spend $7 and get a new one.
1. You have multiple applications accessing the serial port and they are competing with each other
1. You are using Socat to send RS-485 communications from a physical adapter to a remote machine and the network connection is unstable
1. Your equipment is going bad.  This is pretty unlikely and you will probably have other things wrong with the equipment as well.
