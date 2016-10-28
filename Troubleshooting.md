# FED isn't working! What's wrong?

### I'm having trouble printing FED  
+ See our tips at: https://github.com/KravitzLab/FED/wiki/3D-Printed-Components

### I can't upload the Arduino sketch
+ Make sure you have all necessary Arduino libraries downloaded and in the right directory. If you are unfamiliar with this process, Arduino has a fantastic tutorial [here](https://www.arduino.cc/en/Guide/Libraries).  
+ To upload your sketch onto the microcontroller, you have to use a FTDI cable. Make sure that it is working correctly and all the drivers are installed. The first time the FTDI is connected to a computer, drivers are usually installed automatically. If this is the source of problems, a tutorial on using FTDI Friend [here](https://learn.adafruit.com/ftdi-friend/overview)  

### FED is not turning on
+ Make sure battery is charged - the blue LED on the Boost board should be illuminated, and the LED in the power switch should illuminate when depressed.  If either/both of these remains un-lit, check connections and make sure battery is charged.  The Boost contains a battery charging circuit, just plug it in via the microUSB port to charge the battery.<p>

### FED is on but motor is not turning
+ Is the SD card inserted?  FED will remain unresponsive if an SD card is not inserted.<br>
+ If SD card is inserted, check the connections to the motor shield.  The motor shield has connection blocks for two stepper motors. There is an argument in the code that is set to use the M1/M2 connections.  If the stepper is hooked up to M3/M4 try switching them over.
+ Check that the pellet disk can spin freely - if it is not able to spin freely make sure there are no stray plastic bits from the print that are interfering with its movement. 
+ Make sure the IR beam in the pellet well is clear.  If there is a pellet or pellet debris in the well the motor will not turn.

### I finished collecting data, but don't see a CSV file
+ The current script is set to allow users to define the CSV file name. Thus, each new datapoint will be appended to the end of that same file. Each time FED is powered on, or the code is reset, new data will be separated by a row of headers. If a new CSV file for each experiment is desired, make sure to change the line of code which defines the file name. 
```C
#define FILENAME "PELLET_Cage12.csv"
```

### My CSV file has timestamps with the wrong date
+ Update the on-board RTC on the data logger shield.

### FED sometimes dispenses 2 pellets, or the pellet "jumps" out of the well during dispensing
+ Check that you have printed the latest parts from here: https://github.com/KravitzLab/FED/tree/master/3D_Printing_Files.  In older designs this happens ~5% of the time, while in the newest design we have reduced this to below 1% in our testing. Also make sure FED is level in the cage, and the pellet well is positioned correctly.  