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

## The Microcontrollers used

The two microcontollers used in this project were the PIC18F2620 and the PIC18F8722.  The reason behind this choice was manifold.  The PIC18F2620 and PIC18F8722 both tout 3936 bytes of onboard RAM, the importance of which will be evinced later.  More specifically, the PIC18F2620 was selected as it fit our needs perfectly.  It contains a single UART output (used for RS-232 communications), and a single master synchronous serial protocol output (which is used for SPI communication).  The PIC18F8722 is a far more robust chip.  This chip has an 80 pin interface, around 60 of which can be used as general purpose input/outputs.  It contains the Enhanced Capture Compare PWM module which allows for full-bridge implementation of an H-bridge.  Importantly, both of these chips are able to run at a speed of 40 MHz, provided an external clock source of 10 MHz is used.

Probably the most onerous task in developing the code for the individual microcontrollers was the inter-chip communication.  For this, we used one of the standard protocols which is available onboard each microcontroller, SPI (serial peripheral interface).  This task was particularly difficult as the predefined library functions provided by the XC8 compiler proved useless, and each chip bears its own silicon errata affecting the SPI communication interface.  Overcoming these issues proved difficult, but success was had by creating new functions which utilize the inherent hardware functions of the chips.  These are found in the SPIMaster/SPISlave sources and headers.

SPI communication functions in one of four clock modes.  These modes relate to the line polarity, which means that it is either normally low or normally high, and the phase, which means that the clock pulse occurs at the beginning of a clock period or the end of a clock period.  We utilized Mode 00 which is normally low, beginning of clock period.  SPI communication also has the option of sampling location.  Sampling can either take place at the end of a clock period or at the middle of a clock period.  We utilize the middle sampling method.  The SPI communications occur at a speed of 10 MHz, or 10 million bits per second.  This is only achievable as SPI requires no start or stop bits as the protocol is inherently synchronous on the clock provided by the Master.  A Slave Select line was also utilized for communication purposes.  This Slave Select provides two crucial functions: standard in SPI communication, the Slave Select on the master end is implemented by setting a general-purpose I/O pin as an output and toggling it when necessary.  This lets the Slave to which the pin is attached know that it is supposed to be receiving the communication.  The second crucial function that this pin provides, which is inherent in PIC microcontrollers, is that once the Slave Select pin is set high (denoting that the slave should no longer receive data), the SPI module is reset, clearing it of any errors accumulated during the transmission.

PIC microcontrollers utilize the Harvard, rather than Von Neumann, Architecture.  This architecture is unique in that the code space and RAM space are entirely separated.  Because the two memory spaces are separated, the PIC is able to both execute an operation on existing data and grab the next instruction in the same clock cycle.  the PIC performs what is referred to in their documentation as a four stage instruction pipeline.  During each instruction cycle, which in our project occurs at a rate of 10 MHz, four operations take place, which is why the PIC is considered to be operating at a frequency of 40 MHz.  Detailed discussion of this is beyond the scope of this presentation, however.

To access the microcontrollers and provide data we use the RS-232 communication protocol.  A separate module containing a MAX232 chip is required to change the voltage levels to acceptable levels for the PIC.  The Joystick communicates directly to the Slave chips through the use of an analog voltage.  Feedback to the Slave chip is provided through the Resolver, and the output of the Slave chip is a PWM signal which is sent through to an H-bridge which translates that PWM into an average DC voltage which is applied to the motor, producing a DC current.

###The Master Microcontroller

The Master’s code handles several events.  Most notably, the Master is able to receive information and provide information from/to the attached PC or Laptop.  This information is detailed in our documentation on the Master/Slave command protocol.  The primary data transferred involves the PID Loop constants, set point instructions, and position instructions.  The master is responsible for separating values from key words input into the serial interface on the PC and issuing commands to the selected Slave.  The Slave, either Azimuth or Elevation, is selected through other basic commands.

The primary inputs to the Master are commands from the PC and data from the Slave chips.  The Master’s primary outputs are commands to the Slave chip and data to the PC.

###The Slave Microcontrollers

The Slave chip’s primary responsibilities are the transmission and reception of data to/from the master, the calculation and implementation of the PID loop, and the implementation of the joystick.  Interrupts are events which cause the slave to break from it’s main loop and execute a separate set of code related to the specific interrupt.  The interrupts to which the slave reacts are: the timer zero interrupt, the master synchronous serial port one interrupt (MSSP1), the RB0 interrupt, which is an interrupt generated by an event on port B, pin 0, the high-low voltage detect interrupt, and the oscillator fail interrupt.

The timer zero interrupt handles the PID loop.  Each time the interrupt is triggered, the PID loop calculation is run.  This loop calculation involves obtaining data from the Resolver to Digital Converter, calculating the angular error, then implementing the standard PID function using the PID constants provided by the user, and finally sending that value to the motors.  This interrupt occurs every 30 milliseconds.  30 milliseconds may seem like an arbitrary value, however, this was chosen due to the settling time of the Resolver to Digital Converter.  The module we used to perform the conversion has a settling time of 3 milliseconds; extending that by a factor of 10, we arrived at 30 milliseconds.  This time buffer is present to prevent erroneous reads of the Resolver to Digital Converter.

The master synchronous serial port interrupt is entered any time a byte is received over the SPI line.  Once the interrupt is set, the slave enters a synchronous transmission routine with the master, relaying the data which the master has requested.

The RB0 interrupt is attached to the Motor Fault pin of the H-bridge driver.  This ensures that any time the motor driver experiences a failure, the system stops functioning and displays a flashing status LED.

The high-low voltage detect interrupt is activated whenever the voltage falls below a predetermined threshold.  In order to ensure proper operation, the system must remain fairly close to five volts.  This is to prevent any miscommunication with any auxiliary circuitry.  Once the voltage falls below the threshold, all attached LEDs are turned off and the system saves all information to the onboard EEPROM.

The oscillator fail interrupt, as inferred, occurs whenever the primary oscillator fails.  In our case, this is the external oscillator, as selected in code.  If this oscillator is to fail, the system resets and tries to restart the oscillator.

### The Motor

The motor is connected between the two legs of the H-Bridge.  Depending on which MOSFETs are closed, the current will travel one of two directions, thus rotating the motor either clockwise or counterclockwise.  For our project, we used to the motors available to us, which were both brushed DC motors.  Their operating voltage is spec’d at twenty-four volts, meaning that they accept anywhere from zero to twenty-four volts.

Applying the PWM to the appropriate MOSFETs generates an average DC voltage across the motor.  At this point, it begins to output a torque onto the shaft causing it to spin.  The speed at which the motor turns is directly related to the load on the shaft and the amount of voltage (or current) applied to its windings.  
