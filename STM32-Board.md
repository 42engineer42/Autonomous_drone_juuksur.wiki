## Details
Chip: stm32f303rdt6  
Board designer: Jaan Roop

## Connection to PC: 

* Use **J2** port  
* Use the self-made USB cable

## Uploading code:

#### Requirements:
##### Linux:
* stlink-tools package
* programming cable
* board

#### Steps:
1. Connect the board to the pc through J2 port
2. build the code in `Software/juuksur2.1/JuuksurStm32/` using `make`  
Might need to empty `Software/juuksur2.1/JuuksurStm32/build/` but the directory has to exist
3. run `Software/juuksur2.1/JuuksurStm32/flash.sh`

---

## Old Pinout

**PB11** – IBUS (GPIO input)  
**PA3** – RPi RX (USART2)  
**PA2** – RPi TX (USART2)  
**PA14** – SWCLK  
**PA13** – SWDIO  
**PB3** – TRACESWO  
**PB4** – NJTRST  
**PC12** – TFMini TX (UART5)  
**PD2** – TFMini RX (UART5)  
**PC10** – Flight Controller TX (UART4)  
**PA9** – Flight Controller TX (USART1)  
**PF0** – Crystal 16 MHz  
**PF1** – Crystal 16 MHz

### New
#### 4 x RGB LED
**PC7** – RGB Red  
**PC8** – RGB Green  
**PC9** – RGB Blue 
   
**PC1** – RGB Red  
**PC2** – RGB Green  
**PC3** – RGB Blue  
  
**PB0** – RGB Red  
**PB1** – RGB Green  
**PB2** – RGB Blue 
   
**PB12** – RGB Red  
**PB13** – RGB Green  
**PB14** – RGB Blue  

#### Screen and IMU

**PA5** – SPI1_SCL  
**PA6** – SPI1 _MISO  
**PA7** – SPI1_MOSI  
**PB10** – SP1_GPIO_CS (No screen currently)  
**PC4** – SP1_GPIO_CS (IMU)  

#### Bluetooth

**PB9** – USART3_TX  
**PB8** – USART3_RX

## Notes

* IF you reprogram any of the **SDIO pins**. Add while loop into flash.sh and while connected (and running flash.sh) short the 5v and GND of the chip (**for a split second**)  





