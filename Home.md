Welcome to the Autonomous_drone_juuksur wiki!

Juuksur is an autonomous drone that is built to follow a line in indoor conditions.

The drone electronics can be split up to motors, battery, ESCs, Flight Controller, STM32 PCB, Single Board Computer, sensors, and RC receiver.

The drone mechanical parts consist of a carbon fiber frame, 3D printed parts and the propellers for motors.

Since the drone is being redesigned the software is not implement. Teha general idea remains the same. STM32 handles the communication between sensors, FC, RC receiver, and SBC.  
The SBC handles required decision making in autonomous mode using the sensors.  
The FC receives the info from SBC or RC receiver and forwards the required info to ESCs which will drive the motors.