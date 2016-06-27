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

Our goal was to have a system up and running within three months, scratching away at the issue between work and school.  Though the result isn't as polished as we'd like, we were nevertheless successful.  What follows in the various pages is a somewhat thorough presentation of the project, what it consists of, and how it was handled.

![](http://i.imgur.com/4J1RofL.png)
