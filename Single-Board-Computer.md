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
Asus boards should be able to run Android which might provide better performance. Also the Asus boards CPU has more power than RPi (Jetson does not).  

This change will probably require change in camera as well.

---

Currently we went with Nvidia Jetson Nano and a camera module that was advertised for it. 
This required redesign of power delivery and better batteries since Jetson consumes considerably more power than RPI. (Exact measurements have to be taken when it arrives.)  

Since then research would indicate if we are able to utilize the GPU capabilities of Jetson it should easily out perform RPI.  

Because of the possibility of large power requirements it would be best to move the power pins on separate connections.  
Initial estimation of power requirements are 20W. This should be doable, but since motor power consumption is not known we can't be sure.  


