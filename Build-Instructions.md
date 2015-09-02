
# Parts and Tools

## Parts (order one per feeder):
* Sparkfun 
  + Arduino Pro: https://www.sparkfun.com/products/10915 
  + Header pins for the Arduino Pro: https://www.sparkfun.com/products/10007 
  + 7 segment display: https://www.sparkfun.com/products/11442 
  + LiPo boost circuit: https://www.sparkfun.com/products/10255 
  + 6 mAh LiPo battery: https://www.sparkfun.com/products/8484 
  + Motor driver: https://www.sparkfun.com/products/315 
  + Photo Interrupter: https://www.sparkfun.com/products/9299
  + Photo Interrupter board: https://www.sparkfun.com/products/9322
* Adafruit
  + Datalogging shield with on-board RTC:  https://www.adafruit.com/products/1141 
  + SD card: https://www.adafruit.com/products/102
  + Stepper motor: https://www.adafruit.com/products/858 
  + External power button: https://www.adafruit.com/products/482
* 3d printed parts
  + Motor housing: https://tinkercad.com/things/jNIRJIfYwno
  + Motor mounted pellet dispensing disk: https://tinkercad.com/things/0PSvEwvKk3p
  + Food silo: https://tinkercad.com/things/jcfY238ehGv
  + Food silo lid: https://tinkercad.com/things/kS7x3wCyeBI
  + Pellet well: https://tinkercad.com/things/9hzV9pnq3vh
  + Back: https://tinkercad.com/things/2SrzjWa2a9X
  + Cover: https://www.tinkercad.com/things/a9YLO8lncai-fed-face-cover
  + Base: https://tinkercad.com/things/chYkG56Q05W

## Tools:
* FTDI cable for programming the boards: https://www.sparkfun.com/products/9718 
* LiPo charger for recharging LiPo batteries (you may need more than one of these): https://www.sparkfun.com/products/10217 or https://www.adafruit.com/products/1905 
* SD card reader: https://www.sparkfun.com/products/11609 (though some computers come with them)
* Jumper wires: https://www.sparkfun.com/products/12796
* Header pins: https://www.sparkfun.com/products/116
* 4.7k ohm resistors: http://www.amazon.com/E-Projects-4-7k-Resistors-Watt-Pieces/dp/B00BWYS6ZY

# Build the Hardware
1. Solder headers on to Arduino Pro
1. Create motor driver circuit on data logging board.
  + FIXME: Need step-by-step here with drawing
1. Attach motor.
  + FIXME: Show wiring
1. Put together photo interrupter
  + FIXME

# Enclosure
1. 3d print pieces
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
1. Build and upload the code.

# Test
If the photo interrupter is not blocked, the system will move the motor until it is blocked (ideally with a pellet of food). The system logs the time and number of pellets dispensed to the SD card. Note that the file name is that the file is written to is at the top of the Arduino sketch (.ino file).
 
If the photo interrupter is blocked, the system will go to sleep to preserve battery, waking up with the bean is no longer blocked.

# Troubleshooting
FIXME




