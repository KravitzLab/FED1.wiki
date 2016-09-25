# Assemble the Hardware
Latest assembly protocol (updated 09-24-16): https://github.com/KravitzLab/FED/raw/master/doc/FED%20Protocol%20092416.docx

## Electronics
<img src="https://github.com/KravitzLab/FED/blob/master/hardware/SDFED_redPI.png" width=350>

[Tutorial on Arduino shields](https://learn.sparkfun.com/tutorials/arduino-shields)  
[Tutorial on Adafruit motor shield](
https://learn.adafruit.com/adafruit-motor-shield/power-requirements)  
[Tutorial on stepper motors](https://learn.adafruit.com/adafruit-arduino-lesson-16-stepper-motors/overview)  
[Tutorial on powerboost](https://learn.adafruit.com/adafruit-powerboost-1000c-load-share-usb-charge-boost/overview)  

## Enclosure

# Install the Software
1. Install Arduino IDE 1.6.4 or later: https://www.arduino.cc/en/Main/Software
  + Attach the Arduino Pro to the computer via the FTDI cable. 
  + Set the serial port in Arduino IDE (Tools -> Port)
  + Set the board in the Arduino IDE (Arduino Pro)
  + Set the processor (Atmega328, 5V, 16MHz)
1. Clone the source code from github: https://github.com/KravitzLab/FED/tree/master/fed-arduino
1. Put the folders in the library directory in your IDE's library directory. If you are unfamiliar, see Adafruit's [tutorial on installing libraries](https://learn.adafruit.com/adafruit-all-about-arduino-libraries-install-use/arduino-libraries).
1. Open the sketch (FEDMotorShield.ino) in the Arduino IDE.
1. Build the code.
1. Upload the code to the Arduino Pro with the FTDI cable. Note: make sure this is not plugged into the battery. If you need to modify code while running the system (or you want to see the serial debug output for trouble shooting, remove the red wire from the FTDI cable and power the system with the battery (or other power supply).

# Test
If the photo interrupter is not blocked, the pellet dispenser will move the motor to dispense a pellet. When a pellet dispenses and blocks the photo interrupter, the system will go to sleep to preserve battery, waking up when another pellet is taken. The time and number of pellets dispensed are logged on the SD card. The filename of the log can be changed at the top of the Arduino sketch (.ino file).
 






