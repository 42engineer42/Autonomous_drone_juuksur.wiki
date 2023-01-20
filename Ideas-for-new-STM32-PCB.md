## Ideas
* Locking connectors
* Passthrough hole for camera cable. (Careful so the cable doesn't pass near capacitors or inductors)
* Actual SMD connectors
* Reconfigured pinout and traces
* Most capacitors moved beneath the board (Careful not to touch the camera cable (noise))
* If possible more pins brought to the edges of the board
* Addressable LEDs
* More unused pins brought to connectors
* All SMD components on the same side (for hotplate soldering)

## Nice to have
* Bigger connectors
* Support for different Flight Controller connections (Pins brought out)

### LED
* [25-7524](https://ee.farnell.com/mcm/25-7524/addressable-rgb-leds-smd5050-10/dp/2801875?st=addressible%20led)
* [datasheet](https://www.farnell.com/datasheets/2329775.pdf)
* [Capacitor](https://electronics.stackexchange.com/questions/548666/individual-ws2812b-circuit-do-i-need-a-capacitor-power-distribution)

### Voltage Regulator
* [LT1767EMS8-3.3#PBF](https://www.digikey.ee/en/products/detail/analog-devices-inc/LT1767EMS8-3-3-PBF/889281)
* [datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/1767fb.pdf)

## Unintended consequences
* Bigger PCB footprint

## MCU

We chose **[STM32L152RET6](https://www.farnell.com/datasheets/2308905.pdf)** because it had the required GPIO connections, memory capacity and speed. Also the price difference between it and [STM32L151RET6](https://4donline.ihs.com/images/VipMasterIC/IC/SGST/SGST-S-A0003533202/SGST-S-A0003533202-1.pdf?hkey=6D3A4C79FDBF58556ACFDE234799DDF0) was small enough that we chose the one that had LCD capabilities. This was the best option we had because of the chip shortage.

| **Param** | **[STM32L151RET6](https://ee.farnell.com/stmicroelectronics/stm32l151ret6/mcu-32bit-cortex-m3-32mhz-lqfp/dp/2469607)** | **[STM32L152RET6](https://ee.farnell.com/stmicroelectronics/stm32l152ret6/mcu-32bit-cortex-m3-32mhz-lqfp/dp/2469628)** | **[STM32F303RDT6](https://ee.farnell.com/stmicroelectronics/stm32f303rdt6/mcu-32bit-cortex-m4-72mhz-lqfp/dp/2488300?ost=stm32f303rdt6)** |
|---|---|---|---|
| **Core** | ARM Cortex-M3 32MHz | ARM Cortex-M3 32MHz | ARM Cortex-M4 72MHz |
| **Voltage Range** | 1.65V - 3.60V | 1.65V - 3.60V | 2.00V - 3.60V |
| **eeprom** | 16384 B | 16384 B | 0 |
| **flash** | 512 KB | 512 KB | 384KB |
| **ADC** | 21xADC 12-bit | 21xADC 12-bit | 22xADC 12-bit |
| **Comparator** | 2 | 2 | 7 |
| **OPAMP** | 2 | 2 | 4 |
| **Timer** | Timer 32-bit  8xTimer 16-bit | Timer 32-bit  8xTimer 16-bit | Timer 32-bit  9xTimer 16-bit |
| **I2C** | 2 ch | 2 ch | 3 ch |


## Implementation

We were unable to get the chips directly from any retailer so we used [NUCLEO-L152RE](https://www.st.com/content/ccc/resource/technical/document/data_brief/c8/3c/30/f7/d6/08/4a/26/DM00105918.pdf/files/DM00105918.pdf/jcr:content/translations/en.DM00105918.pdf)   
This nucleo comes with identical MCUs so we desoldered them when we needed.  


### NEW PCB

The purpose of the board is to facilitate data transferring between different components.  
The new PCB has as many connectors as possible.  
Most connectors have spares to make debugging easier and to create possible expansions for new sensors.  
There is a GPIO connector that has few extra GPIOs brought out, but two of the pins are also capable of USB.  

Hole in the middle of the board is used for the Flight controller stack. This should allow the mounted electronics to closer to the center of gravity.  
Initially there were 6 PCBs.  
While the nucleos that were bought might have desired components initial design used separately bought components.  


### Questions
Why 4 layer?  
Because the board has so many connections while very little surface area it is required to make the routing possible.

Why ground on the outside?  
Ground layer on the outside helps minimizing the interference.  

Why 5V and 3.3V in the middle?  
To reduce the amount of traces required it was optimal to have the sources as close as possible.

Why are the crystal oscillator and normal oscillator so close to the MCU?  
Noise affects the oscillators allot so it is critical that the oscillators (and their capacitors) are as close as possible.  

Why do the LEDs have so many vias?  
The LEDs may require considerable amount of current so to be safe we added extra vias.  

Why are all the components on the same side?
This makes it easier to use reflow hotplates for soldering. While two sided PCB might be smaller it's preferred to just use more layers since the comfort of soldering is worth it.   

## Mistakes
* The inductor was planned to have 0402 footprint which is too small. (Allium default inductor footprint size)
* Optic flow sensors appear to have more options that use UART rather than the planned SPI interface.









