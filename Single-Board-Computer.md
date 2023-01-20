Previous iterations of Juuksur have used Raspberry Pi's(initially 4B later 3A).  The swap from 4B to 3A was due to the smaller size of the latter.  
Currently main limitations with the solutions are power consumption, size, and performance.  
To solve the performance issues one option was to optimize the existing code. Since that might prove to be futile and the stock of Raspberry Pi's is non existent I decided to switch to a new SBC.  
Currently under consideration are:  
* Nvidia Jetson Nano
* Beaglebone AI 64
* Beagle Black wireless 
* Asus Tinker Board 2
* Asus Tinker Board 2s

I haven't considered all the specs yet but the Nvidia Jetson Nano seems like a really good option. If using Jetson it's important to utilize Vulkan because there is significant performance improvements over OpenGL.    
Asus boards should be able to run Android do the performance which might provide better performance. Also the Asus boards CPU has more power than RPi (Jetson does not).  

This change will probably require change in camera as well.