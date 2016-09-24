
# Parts and Tools

## Parts (order one per feeder):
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
  + 44000 mAh LiPo: https://www.adafruit.com/products/354 (note: an alternative supplier for shipments outside of the US: http://www.all-battery.com/Li-Ion186503.7V4400mAhBattery-31000.aspx)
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


# Build the Hardware
## Soldering electrical components:
1. Solder stackable headers onto Arduino Pro and datalogging shield, and male headers onto motor shield with pins facing the bottom.
![Arduino boards and shields](https://github.com/KravitzLab/FED/blob/74209705721b5837d1917d78afe7f344b76ff445/doc/photos/Arduino%20pro%20and%20shields.jpg)
1. Solder headers on to Arduino Pro, datalogging shield, and motor shield.
1. Connect 5V to motor shield voltage terminal block. (As the boost circuit delivers clean 5V, we put it in the 5V pin. However, the motor shield either wants external power or VIN so does not use the 5V power. You can do the connection with wire jumper.)
1. Attach motor to the M3 and M4 terminal block. The wiring should be orange, pink, red, blue, yellow (it can start at either side of the terminal, red must be in the center).
![Motor Shield Connections](https://github.com/eleciawhite/fed/blob/master/doc/photos/motorShieldConnections.JPG)
1. Put together photo interrupter.
![IR Photo Interrupter ](https://github.com/eleciawhite/fed/blob/master/doc/photos/irPhotoInterrupter.JPG)
1. Connect all three shields together. The order does not matter. 
1. Attach the photo interrupter to power (3V or 5V pin) and ground. Attach the signal to D2 on the board stack.
1. Attach the display to power (3V or 5V pin) and ground. Attach the signal to D9 on the board stack

![Wiring Connections](https://github.com/eleciawhite/fed/blob/master/doc/arduino-wiring-connection.jpg)

# Enclosure
1. 3d print pieces
![FED exploded view](https://github.com/KravitzLab/fed/blob/master/doc/FED_explodedview.PNG)
1. FIXME: Description of how they go together

# Build the Software
1. Install Arduino IDE 1.6.4 or later: https://www.arduino.cc/en/Main/Software
  + Attach the Arduino Pro to the computer via the FTDI cable. 
  + Set the serial port in Arduino IDE (Tools -> Port)
  + Set the board in the Arduino IDE (Arduino Pro)
  + Set the processor (Atmega328, 5V, 16MHz)
1. Clone the source code from github: https://github.com/eleciawhite/fed/
1. Put the folders in the library directory in your IDE's library directory. If you are unfamiliar, see Adafruit's [tutorial on installing libraries](https://learn.adafruit.com/adafruit-all-about-arduino-libraries-install-use/arduino-libraries).
1. Open the sketch (fed-arduino.ino) in the Arduino IDE.
1. Build the code.
1. Upload the code to the Arduino Pro with the FTDI cable. Note: make sure this is not plugged into the battery. If you need to modify code while running the system (or you want to see the serial debug output for trouble shooting, remove the red wire from the FTDI cable and power the system with the battery (or other power supply).

# Test
If the photo interrupter is not blocked, the system will move the motor until it is blocked (ideally with a pellet of food). The system logs the time and number of pellets dispensed to the SD card. Note that the file name is at the top of the Arduino sketch (.ino file).
 
If the photo interrupter is blocked, the system will go to sleep to preserve battery, waking up with the pellet no longer blocks the beam.





