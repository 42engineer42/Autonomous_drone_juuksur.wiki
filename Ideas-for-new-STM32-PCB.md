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



