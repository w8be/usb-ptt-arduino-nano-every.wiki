## Welcome to the usb-ptt-arduino-nano-every wiki!

![](https://github.com/w8be/usb-ptt-arduino-nano-every/blob/main/NanoEvery.jpg?raw=true)

### The usb-ptt-arduino-every sketch is configured to work with Flex Radio Systems SmartCAT application.   It was initially developed by VE2OLM as an idea to have a  ptt switch embedded in a foot switch that could be used to trigger MOX on SmartSDR.  

### I have modified the sketch to use an ISR to detect 'high' or 'low' state of the PTT switch.  

### A 1K Ohm resistor is used as a pullup resistor from the 3.3v pin to the D2 pin.   This pin will connect to the normally open switch on your switch.  Wire the ground pin on the Nano to the ground or common terminal on your switch

### Compile the sketch and load into the Nano. Note the comm port.  This will be the port your Nano communicates to the pc with. 

### Create a new CAT port on SmartCAT.    Use the same port you used to load the sketch with.  
![](https://github.com/w8be/usb-ptt-arduino-nano-every/blob/main/usbptt1.jpg?raw=true)

### Use the log function on SmartCAT comm port to see radio > foot switch interaction. 

### See [ReadMe](https://github.com/w8be/usb-ptt-arduino-nano-every/blob/main/README.md) for more information

![](https://github.com/w8be/usb-ptt-arduino-nano-every/blob/main/footswitchsmall.jpg?raw=true)