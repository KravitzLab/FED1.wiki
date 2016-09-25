The goal for this project was a 5 to 7 day battery life. Several part of the build contribute toward making this possible.  

The Arduino Pro was used in place of a standard Arduino UNO, removing the drain from the USB handling processor. The system is also sent to the deepest sleep possible while awaiting pellet removal ([ref](http://www.gammon.com.au/power)). It stays in sleep until it is woken via an interrupt from the photo interruptor. In our experience, the sleep code extends the battery life of FED from ~1 to ~6 days.

We used a 4.7k ohm resistor in the photo interrupter to limit current to the LED. This may not work as well under bright lighting conditions such as outdoors. (Sparkfun recommends a 220 ohms resistor here). 

A 4400 mAh battery is used. The average sleep current from the system is about 30mA. The system is on for less than 2 seconds per food pellet, at approximately 150mA. If 100 food pellets are dispensed daily, the system spends 0.5% on and 95.5% sleeping. Under otherwise ideal conditions this would lead to (4400 / (30 * .995) + (150 * .005)) = ~150 hours = ~6 days.

Additional things you can do to extend battery life further: <BR>
(EXPERIMENTAL! PROCEED AT YOUR OWN RISK! ie: don't try this if you aren't OK with destroying your boards...)
- Remove the power LEDs on the Boost, Arduino Pro and the data logging shield (remove the resistor or cut its trace)
- Modify the data logging shield to remove power to the SD card when it is not in use (lift pin 3 of U3, connect it to the UNO processor, setting it high when the SD is needed, low when it is not).

We opted not to make these modifications part of the standard build as they required too much mangling of the boards.