## Chaining Multiple LongPixels

It is possible to chain together multiple LongPixel modules and address them individually in software. This is done using the 3-pin Data/Clock/Ground headers on the top and bottom of the PCB. 

[[img/ArduinoDemoSmall.jpg]]

For more information on making the connection between your controller and the first LongPixel in the chain, see the [[Connecting to Controller]] section of the wiki. After that, all you need to do is connect the pins on the output header to the pins on the input header on the next LongPixel, being sure not to cross any wires.

For short runs, 3-pin female-female jumpers work well. These can be found in a variety of lengths and colors on eBay/Amazon/etc. (and available as an optional extra during the LongPixel KickStarter).

[[img/3PinJumper.jpg]]

### Longer Data Connections

It is possible to extend the distance between LongPixel modules beyond the reach of smaller jumper wires. The LongPixel follows the WS2801 datasheet specifications and includes impedance matching resistors on the output headers. Per the datasheet, you should see reliable performance at up to 6 meters between the output on one LongPixel and the input to the next one in the chain. In our testing, we were able to see good performance at up to 10 meters when using a good quality shielded ethernet cable (6 conductors were paired to act as one wire for each of the 3 pins). Of course, each situation is different and your results may vary.

&#9754; [[Connecting to Controller]]    |    [[Code Examples]] &#9755;