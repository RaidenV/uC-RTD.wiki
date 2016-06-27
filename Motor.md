### The Motor

The motor is connected between the two legs of the H-Bridge.  Depending on which MOSFETs are closed, the current will travel one of two directions, thus rotating the motor either clockwise or counterclockwise.  For our project, we used to the motors available to us, which were both brushed DC motors.  Their operating voltage is spec’d at twenty-four volts, meaning that they accept anywhere from zero to twenty-four volts.

Applying the PWM to the appropriate MOSFETs generates an average DC voltage across the motor.  At this point, it begins to output a torque onto the shaft causing it to spin.  The speed at which the motor turns is directly related to the load on the shaft and the amount of voltage (or current) applied to its windings.  