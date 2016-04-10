The LongPixel uses the MOSI and SCLK pins of the common SPI port, available on most micro-controllers and single board computers. Therefore, connecting to your controller of choice will depend on the controller. 

**Note**: Below, Di refers to Long Pixel Data In and Ci refers to Long Pixel Clock In. Ground is not specifically referenced since most controllers have multiple ground pins. Any ground on the controller can be connected to the Long Pixel ground, but you must connect one!

**3.3V Devices**: While the WS2801 chip in the LongPixel will technically function using 3.3V logic levels, it is recommended, especially if your data lines to the LongPixel are long, to use a level shifter to bring the logic level up to 5V.

# AllPixel

This is super easy, because there's only one option.

- Data -> Di 
- Clock -> Ci

# Arduino

Many libraries for the WS2801 chipset for arduino allow you to use any pins you desire, but the standard SPI pin connections for select Arduino boards are below.

- Uno, Pro Mini: D11 -> Di, D13 -> Ci
- Mega: D51 -> Di, D52 -> Ci
- Due, Zero: ICSP-4 -> Di, ICSP-1 -> Ci

# Raspberry Pi

The Pi generally requires using the actual SPI pins connected to /dev/spidev0.0 and on *all* versions of the Pi, from the original Model B to the Zero, or Pi 3, the connection is as follows:

- 19 -> Di
- 23 -> Ci

&#9754; [[Connecting LEDs and Power]]    |    [[Chaining]] &#9755;