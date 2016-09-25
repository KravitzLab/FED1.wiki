
# Parts and Tools

## Parts (order one per feeder):
Download Excel spreadsheet listing all parts: https://github.com/KravitzLab/FED/raw/master/doc/FED%20Github%20BoM.xlsx
* Sparkfun 
  + Arduino Pro: https://www.sparkfun.com/products/10915 
  + Header pins for the Arduino Pro: https://www.sparkfun.com/products/10007 
  + Header pins for the motor shield: https://www.sparkfun.com/products/11417
  + Header pins for the datalogging shield: https://www.sparkfun.com/products/11417
  + Photo Interrupter (GP1A57HRJ00F): https://www.sparkfun.com/products/9299
  + Photo Interrupter breakout board: https://www.sparkfun.com/products/9322
* Adafruit
  + Datalogging shield with on-board RTC:  https://www.adafruit.com/products/1141 
  + SD card: https://www.adafruit.com/products/102
  + Stepper motor: https://www.adafruit.com/products/858 
  + External power button: https://www.adafruit.com/products/482
  + Motor shield *v2*: https://www.adafruit.com/product/1438
  + LiPo boost circuit and recharger: https://www.adafruit.com/products/2465
  + 4400 mAh LiPo: https://www.adafruit.com/products/354 (note: an alternative supplier for shipments outside of the US: http://www.all-battery.com/Li-Ion186503.7V4400mAhBattery-31000.aspx)
* 3d printed parts
  + FED housing: https://tinkercad.com/things/7KE1aGJ8mQC
  + Motor mount: https://tinkercad.com/things/bLlJiq2F1ZJ
  + Rotating disk: https://tinkercad.com/things/femGLA86joK
  + Food silo: https://tinkercad.com/things/jGc6PPoVrBP
  + Food silo lid: https://tinkercad.com/things/bUB8rbBhjrF
  + Pellet funnel: https://tinkercad.com/things/1blFZQajEW2
  + Back Cover: https://tinkercad.com/things/7vJoiiLiyuI
  + Front Cover: https://tinkercad.com/things/1R9PFkXCdUP  
** All design files are also available to download together here: http://www.thingiverse.com/thing:1787971

## Tools:
* FTDI cable for programming the boards: https://www.sparkfun.com/products/9718 
* Jumper wires: https://www.sparkfun.com/products/12796
* Header pins: https://www.sparkfun.com/products/116
* 4.7k ohm resistors: http://www.amazon.com/E-Projects-4-7k-Resistors-Watt-Pieces/dp/B00BWYS6ZY
* Pan head phillips sheet metal screw, No 6 size, 1/4" length: http://www.mcmaster.com/#90184a120/=14ao2aq
* Pan head phillips sheet metal screw, No 2 size, 1/4" length: http://www.mcmaster.com/#90184a050/=14ao1x7
* Nylon 100 degree flat head slotted machine screw, 4-40 thread, 1" length: http://www.mcmaster.com/#90241a253/=14ao2m3
* Nylon hex nut, 4-40 thread size: http://www.mcmaster.com/#94812a200/=14ao32r

# Enclosure 
1. 3d print pieces
![FED assembly view](https://github.com/KravitzLab/FED/blob/master/doc/photos/FED%20Assembly.PNG)

# Assemble the Hardware
Latest assembly protocol (updated 09-24-16): https://github.com/KravitzLab/FED/raw/master/doc/FED%20Protocol%20092416.docx

![Wiring Connections](https://github.com/eleciawhite/fed/blob/master/doc/arduino-wiring-connection.jpg)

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
 






