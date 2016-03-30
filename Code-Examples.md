# Arduino

***FastLED Code Here***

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