## Before You Begin

As stated before, it is assumed that the you, the user, have a basic Electronics understanding. The LongPixel is not designed for those that are unfamiliar with or uncomfortable building/using (potentially) high current DC systems. We do not feel that the LongPixel itself presents any serious hazards when the specifications listed below are observed. That said, since it is up to you, the user, to integrate the LongPixel into your desired system, we expect you to use good judgement. If in doubt, please feel free to ask questions.

## Power Specifications

Input Voltage Range: 12-24VDC (most strips that the LongPixel supports are either 12 or 24VDC)

Maximum Current per R/G/B Channel: 4A

Maximum Total Device Current: **10A**

**Please Note!** While there are 3 channels, the maximum device current is NOT 4A x 3 = 12A! The 10A Max Device Current is set to avoid excess heat build-up. If the LongPixel is in an enclosed case, this could be very important (we strongly recommend a vented enclosure).

## Connecting Input Power

[[img/PowerandLEDConnected.jpg]]

V+ and GND are marked on the front and rear silkscreens. When viewing the board face-up with the 'Maniacal Labs LongPixel' label on top, the power connections are on the left-hand side. V+ is on top, GND is below it.

### Power Supply Recommendations

When designing your system, it is a good idea to determine power supply requirements based on the Absolute Maximum conditions that could be seen based on the maximum ratings of the LEDs you are using. Even if you intend to use software settings to run the LEDs at a lower brightness, it is still a good idea to make sure your power supply could handle a scenario where the LEDs are drawing their maximum rated power (e.g. full brightness, all white).

Since the power supply is one of the most important parts of an LED system, we definitely recommend going with something that you know to be good quality. A little bit extra money spent to get a good quality power supply will go a long way. Here's an example of the kinds of power supplies we've used in some of our projects: [Mean Well Power Supplies](http://www.amazon.com/s/ref=nb_sb_noss_1?url=search-alias%3Daps&field-keywords=mean+well+power+supply)

## Connecting LEDs 

When viewing the board face-up with the 'Maniacal Labs LongPixel' label on top, the LED connections are on the right-hand side. From top to bottom: V+ (12-24VDC), R, G, B.

[[img/LEDHookup_2.jpg]]

**Please Note!** Not all LED manufacturers use the same pinout (as in the example photos). Be sure you identify which wire corresponds to which color channel on your LED strip. _Also note that wire colors may not match their color channels!_

&#9754; [[Connecting LEDs and Power]]    |    [[Connecting to Controller]] &#9755;