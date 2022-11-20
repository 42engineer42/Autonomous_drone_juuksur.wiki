Receiver type: TGY-iA6c  
Remote type: TGY-i6  
Flight Controller: Speedy Bee F405 V3  

## Binding
To bind the receiver and the remote.  
Power off the remote. While powering the remote on hold down the BIND RANGE TEST button (bottom left).  
Remote will enter binding mode.  

Power cycle the receiver and the two should bind to each other.  
Remote will exit the binding mode and receiver should show steady red light (connected).  


## Connecting to Flight controller

For direct c

onnection of the receiver use R2 pin on the flight controller. Connect this to receivers SBUS pin (is IBUS actually).  
Configure the UART2 in Betaflight to Serial RX. (Make sure no other UART is in Serial RX mode)  
For power use the 4V5 pin next to R2 for VCC. For ground use the G pin next to 4V5.  
With this power connection receiver will receive power even through USB connection.  

<img src="https://user-images.githubusercontent.com/89859644/202877627-ef417e57-74a3-460e-bb39-63a98c6d6e73.jpg" alt="Soldered connections for direct receiver to FC connection" width="300" />