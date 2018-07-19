# Introduction
what follows is a description of the hardware used in the ArmBoy gaming system. This is by no means
the only hardware configuration possible, in-fact due to the highly module software design there are infinite
configuration possibilities. For example, one could swap out the d-pad for a analog stick with only
minor software changes in the [ArmboyInputDriver](https://github.com/CanadianCommander/ArmboyInputDriver).
So truly what follows is the super bear bones, default ArmBoy hardware configuration.

# Hardware overview
![wiring diagram](https://github.com/CanadianCommander/armboy-kernel/blob/master/doc/ArmBoyWiringDiagram.png)
*complete wiring diagram for ArmBoy gaming system*

As you can see, the ArmBoy is an assembly of off the shelf parts. These parts when wired as depicted above comprise the ArmBoy handheld gaming system.
A quick note on the wiring schematic connection names. When you see "A26 SD_MISO" this means, Arduino Due Pin A26 to SD_MISO pin on target board. So names
are allways of the format [Arduino board pin] [target pin].

### Components
1. [Arduino Due](https://store.arduino.cc/usa/arduino-due) micro controller as the core of the system.
2. [Sainsmart 3.2" LCD](https://www.sainsmart.com/products/3-2-tft-lcd-touch-screen-with-sd-slot) for display output and SD card port.
3. Lithium-ion battery charge controller such as the [TP4056](https://www.addicore.com/TP4056-Charger-and-Protection-Module-p/ad310.htm) (exact module unimportant).
4. Supplying power is a single cell lithium-ion battery.
5. Boost converter such as [40408 boost converter](https://solarbotics.com/product/40408/) to step up voltage from standard 3.7v of a lipo battery.
6. Custom button arrays, using simple [tact switches](https://www.amazon.ca/Ocr-10Value-Tactile-Momentary-Assortment/dp/B01NAJEVE3/ref=sr_1_1_sspa?ie=UTF8&qid=1531965735&sr=8-1-spons&keywords=tact+switch&psc=1) for user input.
