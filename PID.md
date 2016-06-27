### The PID Loop

At the heart of any control process resides the PID loop.  The PID loop can be thought of as a means to minimize error in a feedback system.  The most common application of such as system is the PI controller which utilizes the first two terms seen in the equation here.

The equation involves three portions.  The proportional portion, the integral portion, and the derivative portion.  The proportional portion of the equation is a direct application of the proportional constant Kp to the error.  Solely utilizing the proportional constant, by setting the integral and derivative constants, Ki and Kd respectively, to zero, yields a constant output to a constant input.  Say that our error is a constant 60 degrees and our Kp is set to 2.  The output to the motors will be a constant 120 on the scale of zero to two-fifty-five, which constitutes the input range for the PIC’s ECCP PWM duty cycle calculation.  The integral portion of the equation is responsible for growing over time with error.  It is an accumulation of error between implementations of the calculation.  Each succeeding error is added to the sum of all prior errors to achieve the integral of the error.  The derivative portion of the equation is responsible for compensating for the rate of change of the error.  It applies the error based on the difference between the previous error and the current error.  The derivative error, however, also tends to produce oscillation and is thus much less frequently used than the prior two.

One issue we encountered early on is what is known as Integral Windup.  This occurs when the newly set angle is far away from the current angle of the motor.  Understandably, this will quickly create a massive integral error which will be difficult to eliminate and almost guarantees an overshoot.  To combat this, a cap was placed on the amount to which the integral error is able to accumulate, that way, even a small overshoot can practically eliminate all of the error accrued by the summation of errors.

The values of the Kp, Ki, and Kd constants are typically calculated through one of several ways which will be detailed in this next section.

### PID Tuning Methods

The Ziegler–Nichols tuning method is a heuristic method of tuning a PID controller. It was developed by John G. Ziegler and Nathaniel B. Nichols. It is performed by setting the I (integral) and D (derivative) gains to zero. The "P" (proportional) gain, is then increased (from zero) until it reaches the ultimate gain , at which the output of the control loop has stable and consistent oscillations. and the oscillation period are used to set the P, I, and D gains depending on the type of controller used:

The Tyreus Luyben tuning method works exactly the same as the Ziegler Nicholes method, however it, uses different values for setting the tuning parameters.  It is said to offer better stability overall.

In our project, we utilized both but found that the Tyreus Luyben method landed us closer to our goal.  Heuristically tuning the PID loop is preferred in many cases as the calculations which consider all factors can become extreme in certain circumstances.
