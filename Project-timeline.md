## Week 1
* First meeting with our mentor
* Discuss project's goals
* Research on the existing projects

## Week 2
This week we did a brainstorming in order to find out what are the best components for our "intelligent t-shirt"(see [materials list](https://github.com/fdmusse/tricot-malin/wiki/Materials-list)). For that, we had to established how far we can go, so the features that we will include for our t-shirt are:
* The t-shirt will interact with an intelligent house, by using simple gestures
* We will be able to measure vital functions (heart beat)
* T-shirt material is washable
* T-shirt contains electrostatic material(that will not affect electronic components)

## Week 3
As we already ordered most of the components and the materials for the t-shirt, we are ready to start the practice. Meanwhile, we prepared our working environment, installed Android IDE and the openhab runtime core.

#### Some research - _electrocardiogram sensors_
During this project we will talk a lot about about sensors and other components, but now we will turn our attention to electrocardiogram sensors. Here, we will often refer to them as **ECG sensors**.

##### How do ECG sensors work?

An ECG sensor measures the electric potential emitted by the heart. In this way, it is capable to offer information about heart frequencies(known as cardiac rhythm). By intercepting the electrical activity from the heart muscle, the ECG sensor can provide precise data about the interval between two heart beats.

##### ECG: measures and interpretation
An electrocardiogram can be examined by following the repeating cycle of three electrical entities:
* **P wave** or _atrial depolarization_
* **QRS complex** _or ventricular depolarization_ (that contains a combination between Q waves, R waves and S waves)
* **T wave** or _ventricular re-polarization_

![Schematic representation of normal ECG (source: wikipedia)](http://upload.wikimedia.org/wikipedia/commons/9/9e/SinusRhythmLabels.svg)

A P-QRS-T sequence (see figure above) is also known as a _heart-beat_ and it consists of an atrial contraction and relaxation, followed by ventricular contraction and relaxation.  

##### Determine heart rate
ECGs can determine two types of heart rates: 
* **Atrial rate** - provided by the frequency of P waves
* **Ventricular rate** -  provided by the frequency of the QRS complex

ECG measures the the ventricular rate by examining the distance from one R wave to the next R wave and it  uses a standard scale to determine the rate.

##### Determine cardiac rhythm


##### ECG sensors and our t-shirt:
For **Tricot Malin** we chose an ECG sensor proposed by **Plessey Semiconductors**(see image below). 

![ECG sensor](http://www.mouser.fr/images/plesseysemiconductors/lrg/PS25203B.jpg)

