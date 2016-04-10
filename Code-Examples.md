# Arduino

NOTE: This example requires the Fast LED Library ([https://github.com/FastLED/FastLED/releases](https://github.com/FastLED/FastLED/releases)).

### Arduino Hook-Up

For this example, an Arduino Uno was used. To use the hardware SPI interface on this device, pin 13 is the Clock ('Ci') connection, and pin 11 is the Data ('Di') connection. _Your pinout may be different depending on the device you use._ Check your devices' documentation to find the correct hardware SPI clock and data pins.

### Arduino Example Code

After you have installed the FastLED library linked above, copy the below code into a new project. If all is working, you should see the LEDs connected to your LongPixel flash Red, Green, Blue, White, Black, and then start a color cycling pattern. Note that this also serves as a verification that the R/G/B channels on your LEDs are connected the right way. If you see a pattern different from R->G->B, check your LED connections on the LongPixel.

```arduino
#include<FastLED.h>

#define NUM_LEDS 2      //Number of LongPixels in the chain
#define BRIGHTNESS 128  //Max LED Brightness, 1-255

CRGBArray<NUM_LEDS> leds;

/*
 * HW SPI: 
 * Pin 13 = CLK
 * Pin 11 = MOSI (DATA)
 */

void setup()
{ 
  FastLED.addLeds<WS2801, RGB>(leds, NUM_LEDS);
  FastLED.setBrightness(BRIGHTNESS);
}

void loop(){ 

  static uint8_t hue;

  fill_solid(leds, NUM_LEDS, CRGB::Red);
  FastLED.show();
  FastLED.delay(500);

  fill_solid(leds, NUM_LEDS, CRGB::Green);
  FastLED.show();
  FastLED.delay(500);

  fill_solid(leds, NUM_LEDS, CRGB::Blue);
  FastLED.show();
  FastLED.delay(500);

  fill_solid(leds, NUM_LEDS, CRGB::White);
  FastLED.show();
  FastLED.delay(500);

  fill_solid(leds, NUM_LEDS, CRGB::Black);
  FastLED.show();
  FastLED.delay(500);

  while (1) {
    fill_solid(leds, NUM_LEDS, CHSV(hue++,255,255));
    FastLED.show();
    FastLED.delay(10);
    if(hue>360){hue=1;}
  }
}
```

# BiblioPixel 

### SPI Mode

Devices like the RaspberryPi and BeagleBoneBlack support directly communicating with the LongPixel over SPI. For more details on how to enable and connect to the SPI pins on these devices, checkout the [SPI Setup](https://github.com/ManiacalLabs/BiblioPixel/wiki/SPI-Setup) page over on the BiblioPixel wiki. Even though it shows strips of LEDs, the connection is the same, using Data In and Clock In.

```python
from bibliopixel import LEDStrip
from bibliopixel.drivers.WS2801 import DriverWS2801, ChannelOrder
import bibliopixel.colors as colors
import time

driver = DriverLongPixel(num=10, c_order=ChannelOrder.RGB, use_py_spi=True, dev="/dev/spidev0.0") # 10 LongPixels in a chain
led = LEDStrip(driver)

for i in range(255):
    for x in led.numLEDs:
        led.set(x, colors.hue_helper(x, led.numLEDs, i)
        led.update()
        time.sleep(0.1)
```

### AllPixel

```python
from bibliopixel import LEDStrip
from bibliopixel.drivers.serial_driver import DriverSerial, ChannelOrder, LEDTYPE
import bibliopixel.colors as colors
import time

driver = DriverSerial(num=10, type=LEDTYPE.WS2801, c_order=ChannelOrder.RGB) # 10 LongPixels chained on the AllPixel
led = LEDStrip(driver)

for i in range(255):
    for x in led.numLEDs:
        led.set(x, colors.hue_helper(x, led.numLEDs, i)
        led.update()
        time.sleep(0.1)
```

&#9754; [[Chaining]]