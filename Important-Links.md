# Arduino #

  * [Main page of the Arduino platform](http://www.arduino.cc)
  * [All Arduino boards and products](http://arduino.cc/en/Main/Products)
  * [Comparison of board specifications](http://arduino.cc/en/Products.Compare)
  * [Arduino boards comparison guide by Sparkfun](https://learn.sparkfun.com/tutorials/arduino-comparison-guide)

## Arduino LilyPad Line ##

![http://arduino.cc/en/uploads/Main/LilyPad_5.jpg](http://arduino.cc/en/uploads/Main/LilyPad_5.jpg)

The LilyPad Arduino is a microcontroller board designed for wearables and e-textiles. It can be sewn to fabric and similarly mounted power supplies, sensors and actuators with conductive thread.

  * [LilyPad platform's main page](http://lilypadarduino.org/)
  * [LilyPad accessories by SparkFun](https://www.sparkfun.com/categories/135)
  * [Sew Electric book](http://sewelectric.org): Sew Electric is a set of LilyPad Arduino tutorials that brings together craft, electronics, and programming.

There are different board models:

  * [LilyPad boards comparison by Sparkfun](https://learn.sparkfun.com/tutorials/arduino-comparison-guide/wearable-arduinos)

  * [LilyPad Arduino](http://arduino.cc/en/Main/ArduinoBoardLilyPad)
  * [LilyPad Arduino Simple](http://arduino.cc/en/Main/ArduinoBoardLilyPadSimple)
  * [LilyPad Arduino SimpleSnap](http://arduino.cc/en/Main/ArduinoLilyPadSimpleSnap)
  * [LilyPad Arduino USB](http://arduino.cc/en/Main/ArduinoBoardLilyPadUSB)


In my opinion (Felipe), to make our choice of LilyPad board, we have first to decide if we want or not our t-shirt to be washable.

### Not washable ###
> If we **don't** intend to make a washable t-shirt, then the **LilyPad USB** should be the better option, as we can sew it permanently to the t-shirt and because it:
    * **is the newest model;**
    * **can be easily programmed** as it has no need of external FTDI (that is, USB-to-Serial converter) as the other LilyPads do;
    * **can easily be connected to a [battery](https://www.sparkfun.com/products/731)** as it has on-board JST connector and LiPo battery charge circuit;
### Washable ###
If we **do** intend to make a washable t-shirt, the **LilyPad SimpleSnap** could be a good idea, as it has [snap fasteners](http://en.wikipedia.org/wiki/Snap_fastener); we could sew one of the halves of the snaps to the t-shirt and then we would be able to easily connect and unsnap (remove) the board from the t-shirt to wash it. Thhis board features a permanently attached battery, but it also has a charging circuit, so this shouldn't be a problem. To charge it, we need a [FTDI board](https://www.sparkfun.com/products/10867) (and we could make a more user-friendly charger), but if we chose the SimpleSnap, we would already have one to program the microcontroller.
    * [Snap fasteners sold at SparkFun](https://www.sparkfun.com/products/11347)
    * [Intro to snap fasteners](http://www.snapsource.com/faqs/introtosnaps.php)

We would also have to think about how would we deal with the other components attached to the t-shirt (for instance, sensors and actuators), as they wouldn't have snap fasteners and would be sewed to the t-shirt. An interesting possibility is using something like the [Snap Bricks](https://www.sparkfun.com/products/retired/10298) which used to be sold by SparkFun. Eahttp://en.wikipedia.org/wiki/Inertial\_navigation\_systemch component is connected to a small [PCB](http://en.wikipedia.org/wiki/Printed_circuit_board), in which some snap fasteners halves are "encrusted"; the corresponding other halves are sewed to t-shirt and connected to the [conductive threads](https://www.sparkfun.com/products/10867) which run across the shirt and connect all the components. When we snap the two halves together, we close the circuit, and the components are then connected to each other as they should. When we want to wash the t-shirt, we can easily unsnap all the components and the only  remaining things in the t-shirt would be the conductive threads and the snap fastener halves, which are washable. If we don't find a commercial version of this PCB, we can easily make our own, like [this guy did](http://www.vladcazan.com/electronics/making-fabric-to-pcb-snapbricks). With the tools and resources we have at the lab, we could make a smaller (and way better looking) version.
  * [Original snap bricks page with board layout files](http://www.fabrick.it/bricks/snap-brick/)
  * We could even use magnetic snap fasteners (like [this one](https://www.sparkfun.com/products/8682), but smaller - do not forget to check if it is conductive) so that the components are more strongly (and safely) connected to the t-shirt.


---


# Movement detection #

  * [Inertial measurement unit on Wikipedia](http://en.wikipedia.org/wiki/Inertial_measurement_unit)
  * [Inertial navigation system on Wikipedia](http://en.wikipedia.org/wiki/Inertial_navigation_system)
  * [Dead reckoning on Wikipedia](http://en.wikipedia.org/wiki/Dead_reckoning)
  * [Accelerometer, Gyro and IMU Buying Guide by SparkFun](https://www.sparkfun.com/pages/accel_gyro_guide)
  * [IMUs sold by SparkFun](https://www.sparkfun.com/categories/160)
  * [What is Degrees Of Freedom on Arduino website](http://playground.arduino.cc/Main/WhatIsDegreesOfFreedom6DOF9DOF10DOF11DOF)
  * [DOF modules on Arduino website](http://playground.arduino.cc/Main/InterfacingWithHardware#DOF): section for multiple sensors combined into a "Degrees Of Freedom" sensor or module
  * [Guide to gyro and accelerometer with Arduino including Kalman filtering](http://forum.arduino.cc/index.php/topic,58048.0.html)
  * [MPU 6050 page on Arduino Playground](http://playground.arduino.cc/Main/MPU-6050)
  * [http://www.varesano.net/projects/hardware/FreeIMU](http://www.varesano.net/projects/hardware/FreeIMU): an Open Hardware Framework for Orientation and Motion Sensing


---


# Fabrics and threads #

  * [Sewing with Conductive Thread at SparkFun](https://learn.sparkfun.com/tutorials/sewing-with-conductive-thread)
  * [How To Get What You Want](http://www.kobakant.at/DIY/): Wearable Technology Documentation
  * [Conductive threads at How To Get What You Want](http://www.kobakant.at/DIY/?p=379)
  * [Fabrics for conductivity, shielding, ESD protection](http://www.lessemf.com/fabric.html)
  * [Conductive materials](http://www.kobakant.at/DIY/?cat=24)
  * [101 on electrotextiles](http://openmaterials.org/materials-101-electrotextiles/)
  * [connecting hardware & software on soft(er) circuits](http://openmaterials.org/connecting-hardware-softwear-on-softer-circuits/)
  * [DIY Wearable Technology](http://www.agamanolis.com/distancelab/database/publications/Perner-Wilson.09.DIY.ISEA.pdf)


---


# openHAB #

  * [OpenHAB's main page](http://www.openhab.org)

---


# Bluetooth #

  * [Bluetooth Basics tutorial at Sparkfun](https://learn.sparkfun.com/tutorials/bluetooth-basics)
  * [Bluetooth modules available at SparkFun](https://www.sparkfun.com/categories/115)
  * [Wireless Buying Guide by Sparkfun](https://www.sparkfun.com/pages/wireless_guide)
  * [Sparkfun Bluetooth Mate Gold](https://www.sparkfun.com/products/12580)
  * [Red Bear BLE Mini](http://redbearlab.com/blemini/)


---


# Biometrics #

  * [Biometric sensors sold by SparkFun](https://www.sparkfun.com/categories/146)
  * [Pulse sensor](https://www.sparkfun.com/products/11574)
  * [Pulse Sensor Getting Started Guide](https://docs.google.com/document/d/1FVFffuKD9OnkTOwxs3dVaxp5LYb4S1aj65MS6lvIZbA/edit?hl=en_US)
  * [Single Lead Heart Rate Monitor - AD8232](https://www.sparkfun.com/products/12650)
  * [Cable - Electrode Pads](https://www.sparkfun.com/products/12970)
  * [Sensor pads](https://www.sparkfun.com/products/12969)
  * [Polar heart rate monitor interface](https://www.sparkfun.com/products/8661)
  * [Heart rate transmitter](http://www.polar.com/en/products/accessories/T31_coded_transmitter)

## Plessey ##

  * [Products at Plessey Website](http://www.plesseysemiconductors.com/epic-plessey-semiconductors.php)
  * [Plessey biomedical sensors at Mouser.fr](http://www.mouser.fr/Sensors/Biomedical-Sensors/_/N-cbp2o/)

### PS25201B ###
  * [Datasheet](http://www.mouser.com/ds/2/613/91841-257240.pdf)
  * [Mouser.fr](http://www.mouser.fr/ProductDetail/Plessey-Semiconductors/PS25201B/?qs=sGAEpiMZZMt1hNLluIiMi%2fhsyZv51UCJ57JjklNZWoo%3d)

### PS25205B ###

  * [Datasheet](http://www.mouser.com/ds/2/613/plesseysemiconductors_PS25205B-492421.pdf)
  * [Mouser.fr](http://www.mouser.fr/ProductDetail/Plessey-Semiconductors/PS25205B/?qs=sGAEpiMZZMt1hNLluIiMi%2fhsyZv51UCJ6S4vfzBimmc%3d)

### PS25203B ###

  * [Datasheet](http://www.mouser.com/ds/2/613/91839-471826.pdf)
  * [Mouser.fr](http://www.mouser.fr/ProductDetail/Plessey-Semiconductors/PS25203B/?qs=sGAEpiMZZMt1hNLluIiMi%2fhsyZv51UCJE2kLw8SdC80%3d)


---


# General #

  * [Ready to Wearable: How to Select and Use Sensors](http://makezine.com/magazine/make-43/what-to-sense/)

# Existing products #

## OMsignal ##

http://www.omsignal.com

Le vêtement biométrique intelligent. Fonctionnalités:
  * Moniteur de fréquence cardiaque
  * Compteur de cqlories
  * Podometre
  * Moniteur du rythme respiratoire
  * Historique de la condition physique

## Smart sensing ##

http://www.smartsensing.fr/technologie-smart-sensing/

## D-Shirt ##

http://www.dailymail.co.uk/sciencetech/article-2568672/Forget-wristbands-smart-T-SHIRT-GPS-sensors-monitor-heart-rate-running-speed-woven-it.html#ixzz3TPdTzqip

Smart T-SHIRT has inbuilt GPS and sensors that monitor your heart rate and running speed.

## Hexoskin ##

http://www.hexoskin.com

  * HEART RATE : Track your heart rate and view your real time ECG with great precision.
  * HEART RATE VARIABILITY : HRV is an essential tool to measure stress and training fatigue to avoid overtraining.
  * BREATHING RATE : Learn to control your breathing, increase your performance and reduce stress.
  * BREATHING VOLUME: Learn what your lung capacity is for each of your activities. Avoid hyperventilation and apnea.
  * ACTIVITY(STEPS, CADENCE & CALORIES) : Your intensity level, steps, and pace are recorded on your dashboard and visible IN REAL TIME on your device.
  * SLEEP : Hexoskin is the ultimate sleep tracking device: measure your resting heart rate, breathing, and sleep positions.

## Cityzen Sciences ##

http://www.cityzensciences.fr/cityzen-sciences-nos-missions/

Cityzen Sciences est une entreprise française créée en 2008, spécialisée dans la conception, création développement de textiles « connectés ».Un textile connecté est un textile doté de micro-capteurs intégrés capables d’effectuer le monitoring d’individus : température, fréquence cardiaque, vitesse et accélération, géolocalisation.

## Stretchable microsystems ##

http://www.cmst.be/groups/StretchTeamPresentation.pdf

CMST develops technologies to make elastic electronic devices, mainly for integration into textiles. The principle behind an elastic microsystem is that an electronic circuit is divided into functional islands (containing the electronic components), which are interconnected by meander shaped, stretchable interconnects.The whole is encapsulated into an elastic polymer.

## Other existing products ##
  * [Myo - Gesture Control Armband](https://www.thalmic.com/en/myo/)