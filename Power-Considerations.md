The goal for this project is a 7 to 10 day battery life. Several part of the build contribute toward making this possible.

The Arduino Pro is used in place of a standard Arduino UNO, removing the drain from the USB handling processor. The system is sent to the deepest sleep possible ([ref](http://www.gammon.com.au/power)). It stays in sleep until it is woken via an interrupt from the photo interruptor. 

The photo interrupter uses a 4.7k ohm resistor to limit current. This may have the effect of not working as well under bright lighting conditions.

The power button LED is not connected, instead the pellets-dispensed display is left on to show the system is working.

A 6000 mAh battery is used. The average sleep current from the system is about 30mA. The system is on for less than 2 seconds per food pellet, at approximately 150mA. If 100 food pellets are dispensed daily, the system spends 0.5% on and 95.5% sleeping. Under otherwise ideal conditions this would lead to (6000 / (30 * .995) + (150 * .005)) = 196 hours ~= 8 days.

Additional things you can do to extend battery life.
- Remove the power LED on both the Pro and the data logging shield (remove the resistor or cut its trace)
- Modify the data logging shield to remove power to the SD card when it is not in use (lift pin 3 of U3, connect it to the UNO processor, setting it high when the SD is needed, low when it is not).
We opted not to make these modifications part of the standard build as they required too much mangling of the board.