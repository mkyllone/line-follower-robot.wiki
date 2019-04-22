This week we started to think about how we can make our robot work like we want. We are using A4953 H-bridges to spin motors and for that we are going to need 4 outputs from Arduino, they are pinned to digital pins 4, 5, 6 and 7. Inputs for sensors are pinned to digital pins 2 and 3.  At this point we thought its enough to have only one power source for the whole system, but we were told that we need separate power sources for motors and for Arduino, we will tell more about this in later weeks. The picture below is approximate.

![](https://github.com/mkyllone/line-follower-robot/blob/test/function.png)

Next we designed a simple circuit board with Eagle. There are places for two H-bridges and wires for inputs, outputs, GND and power source. After creating PNG-files with the traces and the cutout, we made .rml files in fabmodules and fabricated our circuit board using the milling machine in Fablab. PNG-files are below.

![](https://github.com/mkyllone/line-follower-robot/blob/test/mill.png)

![](https://github.com/mkyllone/line-follower-robot/blob/test/top.png)