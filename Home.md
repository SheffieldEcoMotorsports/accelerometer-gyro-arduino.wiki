# MPU6050 tilt meter and accelorometer (REAL TIME)

## Hardware setup

* VCC to either 3.3 V or 5 V
* GND to ground
* SCL to SCL on arduino
* SDA to SDA on arduino
* INT to pin 2 on Uno (must be an interrupt pin, defined in software)

Assuming the pins are the same "L" shaped ones used when writing the code, the pins insert DOWNWARDS for correct readings. If changing pins or orientation update software. This will involve mapping X, Y, Z to yaw, pitch, roll, surge, sway correctly and potentially changing signs in certain parts (this is marked by "//////////// CODE THAT FOLLOWS MAY NEED CHANGING IF ORIENTATION IS CHANGED OR WRONG" in the code).

## Software setup

See code for things to change

## Explenation

Code reads accelerometer and gyroscope values via i2c once per loop. From integrating gyro values wrt time and using acc values, the tilt of the car and the surge/sway are calculated in each loop. Note long continuous changes in velocity (acceleration or turns) will cause the values to drift. This is because gravity is used from the acc to correct the values over a long time. The velocity changes will cause gravity to appear sideways so the values may drift. Changing the proportions in the complementary filter (in definitions) could reduce this effect if required. However reducing the acc proportion too much would cause loss of accuracy. At the end of each loop, a wait loop ensures that each loop is the same length. This simplifies and increases the accuracy of the code so that fixed numbers for time can be used. Lengthening or hanging the program will cause errors!! The loop time can be increased but be sure to update definitions at the top. A line of code exists to measure the loop time. 