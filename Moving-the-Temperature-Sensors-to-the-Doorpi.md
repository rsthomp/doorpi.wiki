There are 3 Temperature Sensors associated with the SIPB office, in 3 locations. One is by the window into the hallway, one is over laptop land, and one is at the end of the hallway. They're all connected to each other through 2 cables in the ceiling (they can run on parasitic power), labeled with their names, and are currently connected to a serial port on the Thornhump server (by the big monitor). Moving them to the Doorpi requires:

 - Rewiring the sensors to the Doorpi
 - Reading from the sensors into the Raspberry Pi

Here's some resources about the sensor and interfacing with the Raspberry Pi: 
 - https://www.modmypi.com/blog/ds18b20-one-wire-digital-temperature-sensor-and-the-raspberry-pi
 - https://raspberrypi.stackexchange.com/questions/8865/multiple-temperature-sensors-with-a-raspberry-pi

Ask someone at SIPB how to ssh into the DoorPi.  