###Init_Accelerometer
* sets up the accelerometer by bit-banging on the I2C
* prints address of accelerometer
* zeros the accelerometer values

###zeroAccelerometer
* takes 100 accelerometer X, Y and Z values and sums them together
* divides the sum by 100 to find the 'flat' x, y and z values

###getXAcc, getYAcc, GetZAcc
* gets the value from the accelerometer
* divide 4096 as that is counts/g in 2g mode (the highest accuracy), taken from the [datasheet](http://www.farnell.com/datasheets/1934982.pdf)
* multiply 9.81 as Earth's gravitational constant
* minus bias as we only want flat values