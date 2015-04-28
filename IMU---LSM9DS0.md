# Introduction of LSM9DS0
We use LSM9DS0 as IMU to mesure the movement. It houses a 3-axis accelerometer, 3-axis gyroscope, and 3-axis magnetometer – nine degrees of freedom (9DOF). Each sensor in the LSM9DS0 supports a wide range.: 
* the accelerometer’s scale can be set to ± 2, 4, 6, 8, or 16 g 
* the gyroscope supports ± 245, 500, and 2000 °/s 
* the magnetometer has full-scale ranges of ± 2, 4, 8, or 12 gauss.

The LSM9DS0 is equipped with a digital interface, but even that is flexible: it supports both I2C and SPI. In our project we use I2C.


#Sensors of LSM9DS0
The LSM9DS0 is one of only a handful of IC’s that can measure three key properties of movement – angular velocity, acceleration, and heading.

* The gyroscope can measure angular velocity – that is “how fast, and along which axis, am I rotating?” Angular velocities are measured in degrees per second – usually abbreviated to DPS or °/s. The LSM9DS0 can measure up to ± 2000 DPS, though that scale can also be set to either 245 or 500 DPS to get a finer resolution.

* The accelerometer measures acceleration, which indicates how fast velocity is changing – “how fast am I speeding up or slowing down?” Acceleration is usually either measured in m/s2 (meters per second per second) or g’s (gravities [about 9.8 m/s2]). If an object is sitting motionless it feels about 1 g of acceleration towards the ground (assuming that ground is on earth, and the object is near sea-level). The LSM9DS0 measures its acceleration in g’s, and its scale can be set to either ± 2, 4, 6, 8, or 16_g_.

* the magnetometer, which measures the power and direction of magnetic fields. Though they’re not easily visible, magnetic fields exist all around us – whether you’re holding a tiny ferromagnet or feeling an attraction to Earth’s magnetic field. The LSM9DS0 measures magnetic fields in units of gauss (Gs), and can set its measurement scale to either ± 2, 4, 8, or 12 Gs.

# Data of sensors
![](https://cdn.sparkfun.com/assets/8/b/b/4/5/9DOF-3axes.png)
The LSM9DS0 measures each of these movement properties in three dimensions. That means it produces nine pieces of data: acceleration in x/y/z, angular rotation in x/y/z, and magnetic force in x/y/z. On the breakout board, the z-axis runs normal to the PCB, the y-axis runs parallel to the short edge, and the x-axis is parallel to the long edge. Each axis has a positive and negative direction as well, noted by the direction of the arrow on the label. 

#Configuration pins for I2C
CSG, CSXM, SDOG, SDOXM, SCL, and SDA are all used for the I2C and SPI interfaces. The function of these pins depends upon which of the two interfaces you’re using.

If you’re using using I2C here’s how you might configure these pins:

* Pull CSG and CSXM HIGH. This will set both the gyro and accel/mag to I2C mode.
* Set SDOG and SDOXM either HIGH or LOW. These pins set the I2C address of the gyro and accel/mag sensors.
* Connect SCL to your microcontroller’s SCL pin.
* Connect SDA to your microcontroller’s SDA pin.
* The board has a built-in 10kΩ pull-up resistor on both SDA and SCL lines. If that value is too high, you can add a second 10kΩ resistor in parallel to divide the pull-up resistance to about 5kΩ.