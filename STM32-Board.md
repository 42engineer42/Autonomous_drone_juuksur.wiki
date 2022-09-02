## Details
Chip: stm32f303rdt6  
Board designer: Jaan Roop

## Connection to PC: 

Use **J2** port  
Use the self-made USB cable

## Uploading code:

#### Requirements:
#### Linux:
* stlink-tools package
* programming cable
* board

#### Steps:
1. Connect the board to the pc through J2 port
2. build the code in `Software/juuksur2.1/JuuksurStm32/` using `make`  
Might need to empty `Software/juuksur2.1/JuuksurStm32/build/` but the directory has to exist
3. run `Software/juuksur2.1/JuuksurStm32/flash.sh`




