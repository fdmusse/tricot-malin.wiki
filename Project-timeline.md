## Week 1
* First meeting with our mentor
* Discuss project's goals
* Research on the [existing products](https://github.com/fdmusse/tricot-malin/wiki/Existing-products)

## Week 2
This week we did a brainstorming in order to find out what are the best components for our "intelligent t-shirt"(see [materials list](https://github.com/fdmusse/tricot-malin/wiki/Materials-list)). For that, we had to established how far we can go, so the features that we will include for our t-shirt are:
* The t-shirt will interact with an intelligent house, by using simple gestures
* We will be able to measure vital functions (heart beat)
* T-shirt material is washable
* T-shirt contains electrostatic material (that will not affect electronic components)

## Week 3
As we already ordered most of the components and the materials for the t-shirt, we are ready to start the practice. Meanwhile, we prepared our working environment, installed Android IDE and the OpenHab runtime core.

### Some research - _electrocardiogram sensors_
During this project we will talk a lot about about sensors and other components, but now we will turn our attention to electrocardiogram sensors. We will often refer to them as **ECG sensors**.
See [here](https://github.com/fdmusse/tricot-malin/wiki/ECG) more details about how ECGs can determine the heart rate and the cardiac rhythm. 

### Inertial Measurement Unit (IMU)
We got our first contact with an IMU, even though its model is not the one that will be used in the projects prototype. We connected a breakout board containing the [MPU-6050 IMU](https://github.com/fdmusse/tricot-malin/wiki/IMU#imu-data-fusing) to an [Arduino Uno](http://www.arduino.cc/en/Main/ArduinoBoardUno). Using its serial communication capabilities, we sent the measures of the sensor to a computer, where a program made in [Processing](https://processing.org/) received and processed them. Finally, the board's movement is reproduced through the display of a 3D model.

![](http://i.imgur.com/XaC9nZO.jpg)

## Week 4

### IMU Data Fusion
We continued our work with IMUs. In order to reach our objective, which is detecting gestures, we need to be able to mesure the angular position of an object. Both accelerometers and gyroscopes present in the IMU allow us to do this individually; however, each one present its problems when estimating an angle.

The idea is then [combining both measures](http://en.wikipedia.org/wiki/Sensor_fusion) to obtain a good estimate. The [Kalman filter](http://en.wikipedia.org/wiki/Kalman_filter) is the ideal solution for this type of problem; nonetheless, it is difficult to understand and to code, and also very demanding in terms of processing power. The Complementary Filter is a simpler solution, which is very easy to implement, demands much less processing power and presents an angle's estimate which is sufficiently accurate for many applications. More details [here](https://github.com/fdmusse/tricot-malin/wiki/IMU#imu-data-fusion).

### OpenHab

During this week we also discovered **Openhab** (open Home Automation Bus), an open source software that supports a variety of features which allows you to interact and to control all types of smarthouse-gadgets from different suppliers. After its installation we observed that it has a very user-friendly (see image below) editors that allows you to configure your own runtime, to define your UIs and to implement your own rules. At the end of the development and of the implementation of the "motion recognition", our t-shirt should be able to "communicate" with an intelligent house, by the use of simple gestures. 

## Week 5

### Schematics
We developed a diagram describing the placement of the desired components in the t-shirt, which can be found [here](https://github.com/fdmusse/tricot-malin/tree/master/img/diagram). A more detailed schematic with the connections between the components used in the final prototype was later developed, and can be found [here](https://github.com/fdmusse/tricot-malin/tree/master/schematic).

## Week 6

### Soldering session 

After receiving a good part of the components ([IMUs](https://github.com/fdmusse/tricot-malin/wiki/IMU#lsm9ds0-breakout-board), Bluetooth module, FTDI board) for our prototype, we went on to solder the required pins. We also got two [JeeNode v6](http://jeelabs.net/projects/hardware/wiki/JeeNode) boards since they run at the same internal voltage (3.3 V) of the IMUs, contrarily to the other boards we have. We we'll use them temporarily until the LilyPads arrive. They came disassembled, so we had to solder all the boards' components.

![Soldering session](http://i.imgur.com/BLQaNbS.png)

## Week 7

### Programming the JeeNode

This week, we had a hard time figuring out how to program the [JeeNode v6 board](http://jeelabs.net/projects/hardware/wiki/JeeNode). To do it, we need to use an USB to TTL serial adapter (in our case, the [BUB II board](http://moderndevice.com/product/usb-bub-ii/), which contains a [FTDI's FT232R chip](http://www.ftdichip.com/Products/ICs/FT232R.htm)), since the JeeNode doesn't have the needed serial to USB capabilities. Since the BUB II is a very flexible and configurable board, we took some time to understand how it works and how should we configure its output and internal voltage to make with work with the JeeNode. We finally managed to make the two work together, and we are now ready to interface it with our [[IMU|IMU]] and to implement the code which will be present in our prototype.

## Week 8

### ReadBear Bluetooth connection

![](http://i.imgur.com/In3RJnH.jpg)

We studied the different possibilities for the Bluetooth connection. We connected the BLE module to an Arduino and then controlled its outputs by pairing the module with our smartphone, which ran a demo application. We also analysed a library that implements the HCI protocol, which enabled us to easily send data from one module to another. Finally, we tried to connect the module directly to our computer's Bluetooth adapter by using the BlueZ, which is the Linux standard Bluetooth module. However, we didn't succeed due to compatibilities problems between the latest version of the library (which supports the BLE technology) and our operating system's version. 

## Week 9

### Bluetooth connection

The Bluetooth connection was finished, using the HCI protocol. A BLE module connected to the microcontroller sends data to another module connected to the computer. The program that receives and interprets the data coming by Bluetooth was made in Python, using the HCI Library of the BLE Mini. 

### Data visualization

We developed the visualization program for the data received from the IMUs. We used [VPython](http://vpython.org/) (also know as visual) to develop it. Our representation shows the received Euler angles and also displays them in an animated 3D box.

## Week 10

### Sewing Session

We sewed some pockets to the t-shirt, where we would put our IMUs and the Bluetooth module. We soldered pins and wires to the lastly received components (buzzer and LEDs).

### Gesture detection algorithm

We implemented a simple gesture detection algorithm, which detects when we turn our arms by approximately 180 degrees when holding it parallel to the ground.

### Adding feedback

We integrated a luminous and sonorous feedback to our system. When a gesture is detected, the LEDs of the corresponding arm will shortly turn on and a buzzer attached to the t-shirt will emit a beep. The signals required to do this are sent back by Bluetooth to the microcontroller by the gesture detection program.

### Integrating everything in the t-shirt

We encountered many problems when integrating all the components to the t-shirt:

* The conductive threads didn't actually conduct current.
  * *Solution:* using a lot of jumper wires, connected to each other with tape.
* We can't connect the jumper wires to the LilyPad SimpleSnap.
  * *Solution:* we used the JeeNode v6 which was used earlier in our project, as it also works internally with 3.3V.
* The JeeNode doesn't have a battery, and neither do we.
  * *Solution:* we made all our tests by feeding the JeeNode by USB, with the FTDI adapater.
* Many wires which we had soldered to our components broke.
  * *Solution:* resolder them.

### Preparation for the presentation

We developed a poster, a flyer, and a video for our final presentation. They can all be found [here](https://github.com/fdmusse/tricot-malin/wiki/Poster-&-Flyer-&-Video).