# Install the Software
1. Install Arduino IDE 1.6.4 or later: https://www.arduino.cc/en/Main/Software
  + Stack the data logger shield on top of the Arduino Pro
  + Attach the Arduino Pro to the computer via the [FTDI](https://learn.adafruit.com/ftdi-friend/overview) cable  
  + Set the serial port in Arduino IDE (Tools > Port > COM#)  
*Note: COM# will vary depending on which port is currently in use*
  + Set the board in the Arduino IDE (Tools > Board > Arduino Proard)
  + Set the processor (Tools > Processor > ATmega328 (5V, 16MHz))
2. Download the Arduino code from: https://github.com/KravitzLab/FED/tree/master/fed-arduino
3. Put the folders in the library directory in your IDE's library directory. If you are unfamiliar, see Adafruit's [tutorial on installing libraries](https://learn.adafruit.com/adafruit-all-about-arduino-libraries-install-use/arduino-libraries).
4. Open the sketch (FED_SD.ino) in the Arduino IDE.
5. Compile and upload the code to the Arduino Pro with the FTDI cable.  
*Note: make sure this is not plugged into the battery. If you need to modify code while running the system (or you want to see the serial debug output for trouble shooting, remove the red wire from the FTDI cable and power the system with the battery (or other power supply).*

# Assemble the Hardware
Latest assembly protocol with photos (updated 10-05-16): https://github.com/KravitzLab/FED/blob/master/doc/FED%20Protocol%20100516.docx

## Electronics
<a href="https://github.com/KravitzLab/FED/blob/master/hardware/SDFED_redPI.png">
<img src="https://github.com/KravitzLab/FED/blob/master/hardware/SDFED_redPI.png" width=700>  
</a>
<b> ## ``**FIXME: INLINE PHOTOS COMING SOON - For now download Word file above for photos of each step**``</b>
<br>
*Note: use heat shrink tubing to protect all soldered joints. Prior to soldering connections, slide a piece of shrink wrap tubing around one of the wires. After soldering the connection, center the tubing on the connection point and use a heat gun to shrink the tubing around the joint.*  

<b> Preparing and labeling connectors </b>

1. Prepare four 2-pin JST connector pairs and label both sides (male and female compliments) “A”, “B”, “C”, and “D”, respectively. Remove the red wire from both sides of connector pair “D”.
 
2. Prepare one 3-pin JST connector pair and label both sides (male and female compliments) “E”.

<b> Arduino Pro microcontroller and stackable shields</b><br>
Click [here](https://learn.sparkfun.com/tutorials/arduino-shields) for more information on Arduino shields.  

1. Solder female stackable headers with sockets on the top side of the microcontroller.  Clip protruding wire from headers on the bottom of the microcontroller.

2. Solder female stackable headers with sockets on the top side of the SD data logging shield.  Leave protruding wires at bottom of the shield.

3. Solder male headers onto the motor shield with pins protruding from the bottom. 

4. Place coin cell battery into slot of SD shield to provide power to the real-time clock module.

5. Jumper the Vin jumper on the motor shield (just above the power block), using the provided 2 pin jumper.

<b> External power button</b><br>
*Note: a latching metal pushbutton has five connections: power, ground, normally closed (NC1), normally open (NO1), and common (C1).*  

1. Solder the 2-pin male connector “A” to C1 (use red wire) and ground (use black wire). Heat-shrink all connections.

2. Solder the 2-pin male connector “B” to + (use red wire) and NO1 (use black wire).  Heat-shrink all connections.

<b> Photo-interrupter </b>

1. Solder photo-interrupter (the black part) to breakout board. 

2. Solder a 4.7K resistor to the front of the breakout board.

3. Solder the male 3-pin connector “E” to the back of the breakout board: Red wire to PWR, Green wire to GND, and white wire to SGL.  

4. Trim all loose wires on photo-interrupter break out board. 

<b> Boost board </b>

1. Solder the 2-pin female connector “A” to 5V and Ground pins on the boost board.
  
2. Solder the black wire from male connector “D” to the additional GND pin on the boost board.  

<b> BNC output cable (optional)</b><br>
*Note: if a BNC output is not desired, print a plug to cover the side hole.*  

1. Solder the 2-pin connector “C” to the terminals of a BNC cable (red wire to central pin, black wire to outside pin).  Note: for assembly, the 2-pin connector must fit through the nut on the BNC plug.  We use a smaller connector, or shave down the JST connector with a razor blade to make it fit.

<b> Motor Shield </b>

1. Twist the red and black wires of the female connector “B” together and solder to Vin.

2. Solder the black wire of the female connector “C” to the ground pin next to ARef, and the red wire of this connector to pin 3.

3. Solder the black wire of the female connector “D” to the ground pin next to Vin.

4. Solder the green wire of the female connector “E” to the ground pin next to 5v, the red wire of this connector to 5v, and the white wire of this connector to pin 2.

## Hardware assembly
<b> Stepper motor and motor shield </b>

1. Secure the 5V stepper motor onto the 3D printed motor mount with two #6 x ¼” sheetmetal screws.

2. Insert rotating disk into motor mount and push down to securely attach to stepper motor shaft. 

3. Twist on 3D printed food silo onto the motor mount making sure the pellet leveler arm is over the hole in the motor mount.

4. Twist on connected pieces from above (steps 4.1.1 – 4.1.3) to the top of the printed base, with the stepper motor positioned towards the back of the base and the hole positioned in the front.

5. Cut the 5-pin connector from the stepper motor wires and strip ~2mm from the end of each wire.

6. Connect wires from stepper motor to the terminal block connectors on the motor shield: red to ground, orange and pink to one motor port (e.g., M1), and blue and yellow to the other motor port (e.g., M2).

<b> External power button </b>

1. Remove the nut from the power button and insert the power button into the hole in the right side of the base. Secure button in place with hex nut. 

<b> Photo-interrupter</b>

1. Place the photo-interrupter into its 3D printed housing. Note: use a heat gun to heat up the housing if the photo-interrupter won’t seat all the way in.

2. String the 3-pin male connector “E” from the photo-interrupter (PWR, GND, and SGL) through the front middle hole of the 3D printed base.

3. Secure the housing into the FED base with two 1” nylon screws and corresponding nuts.

<b> BNC output plug (optional)</b>

1. Insert BNC connector into hole on the left side of the FED base. Secure in place with nut.

2. If BNC connector is not used, plug hole with the 3D printed plug.

<b> Battery and boost board:</b>

1. Connect 3.7V battery pack to the DC/DC boost converter module via the JST 2-pin connection.

2. Mount Arduino Pro inside of the base with FTDI connections facing the power switch, using #4 x ¼” steel sheet metal screws.

3. Screw the Boost board into the case using #2 x ¼” steel sheet metal screws.  Mount Boost with the micro-SD slot pointing down – FED can be charged through this port without opening the case.  

<b> Almost done!  Connecting electronics and powering on FED </b>

1. Connect the five connectors, “A” male to “A” female, “B” male to “B” female, etc.

2. Place the battery inside the 3D printed base and slide the back cover closed.

3. Slide on the 3D printed face plate.

4. Fill food silo with 20mg food pellets.

# Validation  
*Note: prior to powering on a FED system, ensure an SD card is inserted on the SD shield otherwise FED will not dispense pellets. Additionally, ensure power jumper on the motor shield (just above the power block) is in place.*  

1. Power on FED with the power pushbutton and test device functionality by:
    + Manually removing a few pellets from food well and confirm replacement pellets are dispsensed
    + Removing SD card to verify that data was logged properly. Data should be acquired in a comma-separated value (CSV) file name.

If the photo interrupter is not blocked, the pellet dispenser will move the motor to dispense a pellet. When a pellet dispenses and blocks the photo interrupter, the system will go to sleep to preserve battery, waking up when another pellet is taken. The time and number of pellets dispensed are logged on the SD card. The filename of the log can be changed at the top of the Arduino sketch (.ino file).
 






