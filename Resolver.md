### Rotary Resolver

                                      ![](http://i.imgur.com/t6ZpokZ.png)

                                      ![](http://i.imgur.com/f1YCs8Z.png)

The rotary resolver is a system of three uniquely arranged transformer windings that allow you to determine the absolute angle of a shaft based on the amplitude and phase output of two of the windings.  The resolver is arranged such that the two coils for sine and cosine are place 90 degrees from one another.  There is then a third coil which rotates with the shaft.  This is the coil upon which the excitation signal is placed.  By knowing the phase of the excitation signal, one can then determine the angle through the measurement of the two output waves which produce a unique amplitude and phase for each degree.

The reference signal can be anywhere from 100 Hz upwards, though 400 Hz is a typical value as it is a frequency which is typically generated upon aircraft.  In order for the resolver to function properly, it must be geared to a motor.  In larger systems involving brushed/brushless DC motors, this is typically done through a large gear ratio, allowing the resolver to move slowly while the motor rotates quickly.

To determine the position of the resolver we used a chip, the ADS1205, which is a Resolver to Digital Converter.  This converter uses what is known as a Type-II tracking loop to perform a 14 bit conversion of the angle to digitized data.  The Type-II tracking loop works such that the output angles (sine and cosine) are fed back into the converter.  An error is generated if the phase of the output signals doesn’t match the phase of the excitation signal.  The loop attempts to bring that error to zero before committing to the angle.  The chip also compensates for amplitude mismatch between the sine and cosine outputs.

