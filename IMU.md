# Inertial Measurement Unit

Tricot Malin features a [inertial measurement unit](http://en.wikipedia.org/wiki/Inertial_measurement_unit) (IMU) in each arm in order to detect the wearer's gestures and movements. The chosen component for the project is a breakout board sold by Sparkfun featuring the LSM9DS0 integrated circuit made by ST, which is a 9 [degrees of freedom](http://en.wikipedia.org/wiki/Degrees_of_freedom_%28mechanics%29) (DoF) IMU in a single chip.

## LSM9DS0 Breakout Board

![LSM9DS0 IMU breakout board](https://cdn.sparkfun.com//assets/parts/9/3/1/9/12636-01.jpg)

* [Breakout board at Sparkfun](https://www.sparkfun.com/products/12636)
* [Hookup guide](https://learn.sparkfun.com/tutorials/lsm9ds0-hookup-guide)
* [LSM9DS0 datasheet](https://cdn.sparkfun.com/assets/f/6/1/f/0/LSM9DS0.pdf)
* [Breakbout board library at GitHub](https://github.com/sparkfun/LSM9DS0_Breakout)

## Other Links

* [IMUs sold by SparkFun](https://www.sparkfun.com/categories/160)
* [Accelerometer, Gyro and IMU Buying Guide by SparkFun](https://www.sparkfun.com/pages/accel_gyro_guide)

## MPU-6050

While the IMUs which would be integrated in the final product hadn't arrived, a breakout board made by [OpenJumper](http://www.openjumper.com/mpu6050/) containing the [MPU-6050 IMU](http://invensense.com/mems/gyro/mpu6000.html) was used to study how an IMU works and to think about how is it possible to detect a person's movements from the data it provides.

![MPU-6050 IMU breakout board](http://www.openjumper.com/wp-content/uploads/2013/01/mpu6050.jpg)

 * [MPU-6050 on Arduino Playground](http://playground.arduino.cc/Main/MPU-6050)
 * [I2C DevLib Code for MPU-6050](https://github.com/jrowberg/i2cdevlib/tree/master/Arduino/MPU6050)
 * [MPU-6050 board by OpenJumper](http://www.openjumper.com/mpu6050/)
 * [MPU-6050 at I2C DevLib](http://www.i2cdevlib.com/devices/mpu6050#source)
 * [Sketch to calculate MPU-6050 offsets](http://www.i2cdevlib.com/forums/topic/96-arduino-sketch-to-automatically-calculate-mpu6050-offsets/)
 * [MPU-6050 forums at I2C Dev Lib Forums](http://www.i2cdevlib.com/forums/forum/2-mpu-6050-6-axis-accelerometergyroscope-invensense/)
 * [MPU-6050 breakout board sold by SparkFun](https://www.sparkfun.com/products/11028)
 * [MPU-6050: DMP Data from i2cdevlib](http://www.geekmomprojects.com/mpu-6050-dmp-data-from-i2cdevlib/)

## Gyroscopes

 * [Gyroscope at SparkFun](https://learn.sparkfun.com/tutorials/gyroscope)
 * [Gyroscope at Wikipedia](http://en.wikipedia.org/wiki/Gyroscope)
 * [Gyro sensor checkpoints - Epson](http://www5.epsondevice.com/en/sensing_device/gyroportal/checkpoint.html)
 * [Gyroscope at Sensor Wiki](http://www.sensorwiki.org/doku.php/sensors/gyroscope)
 * [Video: MEMS Gyroscopes - ST](https://www.youtube.com/watch?v=A03AENwOVNY)

## IMU Data Fusion

The objective is using the data provided by an IMU to measure the angular position of an object. Theoretically, we could use either the gyroscopes or the accelerometers of the IMU individually to determinate it, but we will see that different problems introduced by each type of sensor will make it necessary to combine them to obtain a proper result.

### Gyroscope

A gyroscope (gyro) measures angular velocity, that is, the rate of change of the angular position over time.

![angular_velocity](http://www.pieter-jan.com/images/equations/thetadot.png)

Assuming that the initial position is known (in this case, zero), we could find the angular position through integration (the third part of the equation is the digital approximation of the integral, with Ts being the sampling period):

![angular_position](http://www.pieter-jan.com/images/equations/theta.png)

This method works well in the **short-term**, but brings a problem over a long duration. Ideally, when measuring the gyro's output when it is still, we would read zero; however, we will always have a slight non-zero error, called bias drift. Due to the integration of this error, the estimate of the angle will **drift** away from its true value (the small rate will keep adding to the angle until it is far away from the actual angle).

### Accelerometer

An accelerometer measures linear acceleration, including the acceleration of gravity. Since we know the magnitude of gravity, we could theoretically use trigonometry to calculate the object's angle when it is still, since the only acceleration measured by the accelerometer would be the one caused by gravity. Nonetheless, every small force working on the object (**noise**) would disturb our measurement completely. The accelerometer cannot distinguish a real acceleration from gravity, which makes it bad for short-term angle estimate; however, it is reliable in the **long-term**, as its average will be very close the gravity vector. 

### Links

 * [IMU Data Fusing: Complementary, Kalman, and Mahony Filter](http://www.olliw.eu/2013/imu-data-fusing/)
 * [Kalman filter vs Complementary filter](http://robottini.altervista.org/kalman-filter-vs-complementary-filter)
 * [The Balance Filter](https://b94be14129454da9cf7f056f5f8b89a9b17da0be.googledrive.com/host/0B0ZbiLZrqVa6Y2d3UjFVWDhNZms/filter.pdf)
 * [IMU and Complementary Filter](http://www.instructables.com/id/PCB-Quadrotor-Brushless/step14/IMU-Part-1-Sensors/)
 * [A Comparison of Complementary and Kalman Filtering](https://www.mit.bme.hu/system/files/oktatas/targyak/7206/A_comparison_of_complementary_and_kalman_filtering.pdf)
 * [Gyroscopes, Accelerometers and the Complementary Filter](https://bayesianadventures.wordpress.com/2013/10/20/gyroscopes-accelerometers-and-the-complementary-filter/)
 * [Reading a IMU Without Kalman: The Complementary Filter](http://www.pieter-jan.com/node/11)
 * [Open source IMU and AHRS algorithms](http://www.x-io.co.uk/open-source-imu-and-ahrs-algorithms/)
 * [Open source AHRS with x-IMU](http://www.x-io.co.uk/open-source-ahrs-with-x-imu/)