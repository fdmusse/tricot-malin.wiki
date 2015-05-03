An ECG sensor measures the electric potential emitted by the heart. In this way, it is capable to offer information about heart frequencies(known as cardiac rhythm). By intercepting the electrical activity from the heart muscle, the ECG sensor can provide precise data about the interval between two heart beats.

##### ECGs: measures and interpretation
An electrocardiogram can be examined by following the repeating cycle of three electrical entities:
* **P wave** or _atrial depolarization_
* **QRS complex** _or ventricular depolarization_ (that contains a combination between Q waves, R waves and S waves)
* **T wave** or _ventricular re-polarization_

![Schematic representation of normal ECG (source: wikipedia)](http://upload.wikimedia.org/wikipedia/commons/9/9e/SinusRhythmLabels.svg)

A P-QRS-T sequence (see figure above) is also known as a _heart-beat_ and it consists of an atrial contraction and relaxation, followed by ventricular contraction and relaxation.  

##### Determine heart rate and the cardiac rhythm

ECGs can determine two types of heart rates: 
* **Atrial rate** - provided by the frequency of P waves
* **Ventricular rate** -  provided by the frequency of the QRS complex

ECG measures the the ventricular rate by examining the distance from one R wave to the next R wave and it  uses a standard scale to determine the rate.

##### ECG Measurements 

For a simple ECG measurement only two electrodes can placed on the patient's chest, on each side of the heart (here, heartbeats have the highest amplitude). 



##### ECG sensors and our t-shirt:
For **Tricot Malin** we chose an ECG sensor proposed by **Plessey Semiconductors**(see image below). This kind of sensors do not require direct contact with the skin, so they can be used through the clothing.

![ECG sensor](https://raw.githubusercontent.com/fdmusse/tricot-malin/master/img/ecg/ecgSensor.png)

A single electrocardiogram sensor can be able to read the electric potential, but using at least two ECG sensors in a differential mode, will help us to determine the local electric field.  

The solid state ECG sensor PS25201B  from **Plessey Semiconductors** that we use for our smart t-shirt has an ultra  high impedance. Its resolution is as good or even better than the ordinary wet electrodes. It has a large coupling capacitance to the body (around 250pF), which means that its internal electrometer can be used in differential mode to recover true surface potential ECG signals from the surface of the skin. A typical 
ECG signal at the surface of the skin is 1mV p-p. The figure below represents a differential measurement of body (skin) surface potential in order to produce an ECG trace:

![](http://i.imgur.com/ZjzABYJ.png)

In the next figure we present you a comparison between two vectors from a pair of EPIC sensors (top) and two conventional Ag/AgCl  electrodes (bottom) :

![](http://i.imgur.com/PyDZNpY.png) 

