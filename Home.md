# Warning
**If any of 0V, 5V, ON/OFF, power or the RPi gets in contact with the Hendi Chassis the cooker and RPi will be damaged beond repair.**

# Hendi basics
![Hendi induction cooker](https://www.hendi.eu/ais/ais_data/category26/category9/article2/articlegroup4/239780_image1/preview)

In the original setup a potentiometer with a built in switch is used. The switch switches the power on/off and the potentiometer controls the power. With 5V on the power pin 500W is set and with 0.8V 3500W) is set.
Backside/terminals of the potentiometer:

![Potentiometer terminals](https://shbf.se/bryggaren/download/file.php?id=1857&t=1) 

# Interface
To interface a Hendi induction cooker it's necessary to isolate the cooker (that is the chassis and all signal wires) from the RPi. For example with opto couplers. This is an example of a working schematic (tested with FOD817B opto couplers):
![Hendi interface schematic](https://shbf.se/bryggaren/download/file.php?id=1866&mode=view) 

By adding two relays and some kind of control for them it would be easy to switch between external control and original control of the Hendi cooker

# How to use
## CraftBeerPi 2
See [CBP2 wiki](https://github.com/Manuel83/craftbeerpi/wiki/Hendi-Induction-cooker-model-3500-M--Setup)

## CraftBeerPi 3
See https://github.com/AHm74/hendictrl

# How to tune the PID controller
...
