#uC-RTD
_An 8-bit-PIC-based Servo Loop_

**Project members:**

_Alex Baum_ <br>
Programming/Hardware Design

_Josh Hart_ <br>
Hardware Design/Board Layout

##Scope 
This is nothing more than a project designed to emulate some of the stuff we work with on a daily basis doing it, however, at a fraction of the price and a third of the functionality.

What you have here is the heart of a very basic Servo Loop.  The term Servo Loop is somewhat of an industry slang for the process by which a motor is controlled through a PID loop.  It's position, velocity, and acceleration are determined by position feedback.  Position feedback can occur through a couple of different methods, but to emulate what it is we find ourselves using daily, we chose a Resolver as our feedback mechanism.

Our goal was to have a system up and running within three months, scratching away at the issue between work and school.  Though the result isn't as polished as we'd like, we were nevertheless successful.  Here is a somewhat thorough presentation of the project, what it consists of, and how it was handled.

### The Motor

The motor is connected between the two legs of the H-Bridge.  Depending on which MOSFETs are closed, the current will travel one of two directions, thus rotating the motor either clockwise or counterclockwise.  For our project, we used to the motors available to us, which were both brushed DC motors.  Their operating voltage is spec’d at twenty-four volts, meaning that they accept anywhere from zero to twenty-four volts.

Applying the PWM to the appropriate MOSFETs generates an average DC voltage across the motor.  At this point, it begins to output a torque onto the shaft causing it to spin.  The speed at which the motor turns is directly related to the load on the shaft and the amount of voltage (or current) applied to its windings.  
