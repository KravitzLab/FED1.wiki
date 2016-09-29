# Install the Software
1. Install Arduino IDE 1.6.4 or later: https://www.arduino.cc/en/Main/Software
  + Stack the data logger shield on top of the Arduino Pro
  + Attach the Arduino Pro to the computer via the [FTDI](https://learn.adafruit.com/ftdi-friend/overview) cable  
  + Set the serial port in Arduino IDE (Tools > Port > COM#)  
*Note: COM# will vary depending on which port is currently in use*
  + Set the board in the Arduino IDE (Tools > Board > Arduino Proard)
  + Set the processor (Tools > Processor > ATmega328 (5V, 16MHz))
1. Clone the source code from github: https://github.com/KravitzLab/FED/tree/master/fed-arduino
1. Put the folders in the library directory in your IDE's library directory. If you are unfamiliar, see Adafruit's [tutorial on installing libraries](https://learn.adafruit.com/adafruit-all-about-arduino-libraries-install-use/arduino-libraries).
1. Open the sketch (FED_SD.ino) in the Arduino IDE.
1. Build the code.
1. Upload the code to the Arduino Pro with the FTDI cable.  
*Note: make sure this is not plugged into the battery. If you need to modify code while running the system (or you want to see the serial debug output for trouble shooting, remove the red wire from the FTDI cable and power the system with the battery (or other power supply).*

# Assemble the Hardware
Latest assembly protocol (updated 09-24-16): https://github.com/KravitzLab/FED/raw/master/doc/FED%20Protocol%20092416.docx

## Electronics
<a href="https://github.com/KravitzLab/FED/blob/master/hardware/SDFED_redPI.png">
<img src="https://github.com/KravitzLab/FED/blob/master/hardware/SDFED_redPI.png" width=700>  
</a>
*Note: use heat shrink tubing to protect all soldered joints. Prior to soldering connections, slide a piece of shrink wrap tubing around one of the wires. After soldering the connection, center the tubing on the connection point and use a heat gun to shrink the tubing around the joint.*  

<b> Arduino microcontroller and stackable shields</b><br>

1. Solder stackable headers onto the top sides of the Arduino Pro and Adafruit data logging shield. Clip protruding wire from headers on the bottom of the Arduino Pro. Solder male headers onto an Arduino motor shield with pins protruding from the bottom. Click [here](https://learn.sparkfun.com/tutorials/arduino-shields) for more information on Arduino shields.  
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/Arduino%20pro%20and%20shields.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/Arduino%20pro%20and%20shields.jpg" height="200">  
</a>
1. Mount Arduino Pro inside the base using steel mounting screws. Stack data logging shield on top.  
1.  Create a ground line using a row on the prototyping area of the motor shield by soldering a piece of stripped wire from the peripheral ground (near D13) along the row of through holes.  
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/Motor%20ground.png">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/Motor%20ground.png" height="200">  
</a>

<b> External power button</b><br>
*Note: a latching metal pushbutton has five connections: power, ground, normally closed (NC1), normally open (NO1), and common (C1).*  

1. Solder male half of the 2-pin connector to common (C1, red) and ground (black), and solder a 10cm wire to the (+) pin (this will provide power to the Arduino once the switch is depressed). Heat shrink all connections.  
1. Add a short jumper wire between the (+) terminal and NO1 (this will illuminate the LED in the switch when FED is powered). Heat shrink all connections.   
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/Power%20button.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/Power%20button.jpg" height="200">  
</a>

<b> BNC output cable (optional)</b><br>
*Note: if a BNC output is not desired, print a plug to cover the side hole.*  

1. Solder a 7cm wire to the signal connection of the BNC female chassis mount connector and heat shrink connection. Solder another 7cm wire to the other ground ring.  
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/BNC.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/BNC.jpg" height="200"> 
</a>

<b> Infrared Photo Interrupter</b><br>

 1. Solder photointerrupter, a 4.7K resistor, and three long wires to the back of the breakout board (power, ground, and signal).  
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/Photointerrupter.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/Photointerrupter.jpg" height="150">
</a>
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/Photointerrupter%20resistor.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/Photointerrupter%20resistor.jpg" height="150">
</a>
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/Photointerrupter%20wired.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/Photointerrupter%20wired.jpg" height="150">  
</a>

<b> Boost board</b><br>

1. Solder the female half of the 2-pin connector to the 5V and ground pins on the boost board. More details on it [here](https://learn.adafruit.com/adafruit-powerboost-1000c-load-share-usb-charge-boost/overview)  
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/Powerboost1.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/Powerboost1.jpg" height="200">   
</a>

## Enclosure

<b> Stepper motor and motor shield</b><br>

1. Secure a 5V stepper motor onto the 3D printed motor mount with two self-drilling screws.  
1. Insert rotating disk into motor mount and push down to securely attach to stepper motor shaft.  
1. Twist on 3D printed food silo onto the motor mount, making sure the pellet leveler arm is over the hole in the motor mount.  
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/Stepper%20motor%20to%20mount.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/Stepper%20motor%20to%20mount.jpg" height="200">
</a>
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/Disk%20to%20motor%20mount.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/Disk%20to%20motor%20mount.jpg" height="200">
</a>
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/Food%20silo.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/Food%20silo.jpg" height="200">  
<a>
1. Twist on connected pieces from above steps to the top of the printed base, with the stepper motor positioned towards the back of the base and the hole positioned in the front.  
1. Connect outputs from the 5-pin cable connector on the stepper motor to the terminal block connectors on the motor shield: red to ground, orange and pink to one motor port (e.g., M3), and blue and yellow to the other port (e.g., M4). For more details, check out these tutorials on the [motor shield](https://learn.adafruit.com/adafruit-motor-shield/power-requirements) and [stepper motor](https://learn.adafruit.com/adafruit-arduino-lesson-16-stepper-motors/overview).  
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/FED%20assembly1.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/FED%20assembly1.jpg" height="200">  
</a>
*Note: the second argument in the line of code below corresponds to which motor port is used (1=M1,M2 or 2=M3,M4).*  
`Adafruit_StepperMotor*gPtrToStepper=gMotorShield.getStepper(MOTOR_STEPS_PER_REVOLUTION,2);`   

<b> External power button and BNC output cable</b><br>

1. Insert power button from the outside in, on the right side of the 3D printed base. Secure button in place with hex nut.  
1. Solder the signal wire (C1) to the voltage-in pin (Vin) on the motor shield.  
1. Insert BNC from the outside in on the left side of 3D printed base. Screw ground ring and hex nut from the inside to secure in place.  
1. Solder signal and ground wires from the BNC to D3 and ground on the motor shield, respectively.  
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/FED%20assembly2.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/FED%20assembly2.jpg" height="200">
</a>
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/FED%20assembly5.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/FED%20assembly5.jpg" height="200">  
</a>
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/FEDTTL_plug.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/FEDTTL_plug.jpg" height="200">  
</a>

<b> Infrared Photo Interrupter</b><br>

1. Insert photointerrupter arms through the back of the food well. String the three wires through the front to the inside of the FED base. Secure the food well with two nylon machine screws and hex nuts.  
1. Connect wires from the photointerrupter to the motor shield: signal, power, and ground from the photointerrupter to D2, 5V, and GND on the motor shield, respectively.  
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/Funnel%20back%20wired.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/Funnel%20back%20wired.jpg" height="200">
</a>
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/Front%20funnel.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/Front%20funnel.jpg" height="200">
</a>
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/FED%20funnel.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/FED%20funnel.jpg" height="200">  
</a>

<b> Battery</b><br>

1. Connect a 3.7V battery pack to the DC/DC boost converter module via the JST 2-pin connection.  
1. Supply power to the system by connecting the male and female 2-pin connectors.  
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/FED%20battery%20booster.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/FED%20battery%20booster.jpg" height="200">  
</a>

Lastly, stack motor shield on top of the data logger and place all components inside the FED base. Slide the back cover closed to contain all electronics. Fill food silo with pellets and cap.  
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/FED%20back.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/FED%20back.jpg" height="200">
</a>
<a href="https://github.com/KravitzLab/FED/blob/master/doc/photos/FED%20back2.jpg">
<img src="https://github.com/KravitzLab/FED/blob/master/doc/photos/FED%20back2.jpg" height="200">  
</a>

# Validation  
*Note: prior to powering on a FED system, ensure an SD card is inserted on the SD shield otherwise FED will not dispense pellets. Additionally, ensure power jumper on the motor shield (just above the power block) is in place.*  

1. Power on FED with the power pushbutton and test device functionality by:
    + Manually removing a few pellets from food well and confirm replacement pellets are dispsensed
    + Removing SD card to verify that data was logged properly. Data should be acquired in a comma-separated value (CSV) file name.

If the photo interrupter is not blocked, the pellet dispenser will move the motor to dispense a pellet. When a pellet dispenses and blocks the photo interrupter, the system will go to sleep to preserve battery, waking up when another pellet is taken. The time and number of pellets dispensed are logged on the SD card. The filename of the log can be changed at the top of the Arduino sketch (.ino file).
 






