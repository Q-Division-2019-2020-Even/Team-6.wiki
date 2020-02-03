# Gathering Pertinent Information
##  1.Introduction to robotic arms:
The end effector, or robotic hand, can be designed to perform any desired task such as welding,
gripping, spinning etc., depending on the application. For example, robot arms in automotive
assembly lines perform a variety of tasks such as welding and parts rotation and placement
during assembly. In some circumstances, close emulation of the human hand is desired, as in
robots designed to conduct bomb disarmament and disposal.

## 2.Types of robotic arm:
### Cartesian Robot / Gantry Robot:
 Used for pick and place work, application of sealant,
assembly operations, handling machine tools and arc welding. It's a robot whose arm has three
prismatic joints, whose axes are coincident with a Cartesian coordinator.
### Cylindrical Robot:
 Used for assembly operations, handling at machine tools, spot welding, and
handling at die-casting machines. It's a robot whose axes form a cylindrical coordinate system.
Spherical Robot / Polar Robot (such as the Unimate): Used for handling at machine tools,
spot welding, die-casting, fettling machines, gas welding and arc welding. It's a robot whose axes
form a polar coordinate system.
### SCARA robot:
 Used for pick and place work, application of sealant, assembly operations and
handling machine tools. This robot features two parallel rotary joints to provide compliance in a
plane.
### Articulated Robot:
 Used for assembly operations, die-casting, fettling machines, gas weilding,
arc welding and spray painting. It's a robot whose arm has at least three rotary joints.
### Parallel Robot:
 One use is a mobile platform handling cockpit flight simulators. It's a robot
whose arms have concurrent prismatic or rotary joints.
Anthropomorphic Robot: Similar to the robotic hand Luke Skywalker receives at the end of
The Empire Strikes Back. It is shaped in a way that resembles a human hand, i.e. with
independent fingers and thumbs.

## 3.Robotics arm design:
Robotic arm design is the mechanical component sketch before fabricating process. Overall
design of the robotic arm use simple arm link, base and linear actuator. The important thing
about the robotic arm design is the dimension. The design must achieve the required dimension
to match with the linear actuator torque.
Basically, mechanical part of robotic arm can be bought at fabricating company which allowing
any design from Solidworks to be fabricate.
![](https://i.pinimg.com/originals/a4/63/9d/a4639d499d14aaedc7b6ce3637c1c301.jpg)

## Actuators:
Actuators for each movement of degrees.Our topic is of 5 degrees of freedom so we require 5 actuators.
Actuators play the same role the muscles play in the human arm - they convert storedenergy into movement. Actuators are used to move a robot’s manipulator joints.

## Types of actuators:
![](https://lh3.googleusercontent.com/proxy/345getOyQ2b0pJHqGoBMFSaikjVYvfas0TQ5Q_X28BrvnpOJnBULK95y1wVBBk2JYREboA6jeQVToR_HELZkuY4_Tu9wxdtvkaum085ZdGZaEIB32gA6AwpHVPAo)
### 1.pneumatic actuators:
 Pneumatic actuators employ apressurized gas to move the manipulator joint. They are inexpensive and simple, buttheir movement is not precise .

![](https://www.engineersedge.com/hydraulic/images/hydrau3.gif)

### 2.hydraulic actuators:
Hydraulic actuators on the other hand employ a pressurized liquid (typically oil)
 to move the manipulator joint. They are quite common and offer very large forcecapability as well as high power-to-weight ratios.The main **disadvantages** of hydraulic actuators are their accompanying apparatus (ﬂuid pumps and storage tanks)and problems with ﬂuid leaks .

![](https://actuatedvalvesupplies.com/app/uploads/2018/12/AVA-TCR60-Image-2-600x400.png)
### 3.Electrical actuators:
Electric motor-driven actuators provide smoother movements, can be controlled veryaccurately, and are very reliable. However, these actuators cannot deliver as muchpower as hydraulic actuators of comparable mass. Nevertheless, for modest poweractuator functions, electrical actuators are often preferred. The various types ofelectric motors used as actuators for robotic applications are direct current (dc)motors, stepper motors and servo motors .

|SL no.|components|Mechanism|
|-|-|-|
|1.|D.C Battery|power supply|
|2.|Arduino uno|it is the micropocessor,graphics processing|
|3.|Breadboard|Gives an easy  circiting way|
|4.|Gripper||Holds the package properly|
|5.|Ball Bearings|reduces friction,helps in rotation|
|6.|sensors|Detcts the item to be placed|
|7.|wires|carries current|
|8.|D.C motors|
|9|Matllab|used in proogramming devices|
|10.|usb cable|used foe connections|


## cost:
|sL.no.|parts/components|price|
|-|-|-|
|1.|Breadboard|130-450rs|
|2.|arduino|500-750rs|
|3.|D.C motors|129-300rs|
|4.|D.C battery|290-500rs|
|5.|Wires|50-100rs|
|6.|sensors|199rs|




### Motor Selection
### 3.6.1 Gripper joint:

A standard mini servo gripper template from Lynxmotion
®
 Robotics was used toimplement the gripper design. It is based around two counter-rotating gears which uselevers to make the grippers open and close laterally (Lynxmotion.com, 2013).The design uses a Hitec
®
 HS-225MG servo. Thus, a Hitec
®
 HS-225MG servo wasselected to provide the needed torque for the opening and closing of the gripper jaws.Note: The 'MG' added to the servo name is an abbreviation for 'Metal Gear'. Itindicates that the drive gears of the servo are made of metals as opposed to plasticsused for most standard servos.
 
79
### 3.6.2 Wrist joint:

Total resistive torque at wrist joint = T
4g
 + T
4i
 = 6.012 x 10
-5
N-m or 6.012 x10
-4
kg-cmThus a Hitec
®
 HS-225MG servo with a torque rating of 3.9kg.cm was selected toprovide sufficient torque at the joint.

### 3.6.3 Elbow Joint:

Total resistive torque at elbow joint = T
3g
 + T
3i
 T
3g
= 0.2707N.mT
3i
= 0.0049N.mHence;Resistive torque at elbow joint = 0.2707N.m +0.0049N.m = 0.2756N.m or2.756kg.cm. Thus a Hitec
®
 HS-422 standard servo with a torque rating of 3.30kg.cmat 4.8volts was selected to provide the torque needed at the joint location.The extra torque of 0.544kg.cm caters for the extra resistive torque due to inertia ofthe payload, servo bearing friction, irregularities in the robot frame design and futuremodifications of the arm design.

### 3.6.4 Shoulder Joint:

Total resistive torque at shoulder joint = T
2g
 + T
2i
 T
2g
= 0.5903N.mT
2i
= 0.0152N.mHence;Resistive torque at shoulder joint = 0.6055N.m or 6.055kg.cm
 
80Thus a Hitec
®
 HS-645MG Ultra Torque servo with a torque rating of 7.70kg.cm at4.8volts was selected to provide the torque needed at the joint location. The extratorque of 1.645kg.cm caters for the extra resistive torque due to inertia of the payload,servo bearing friction and irregularities in the robot frame design.

### 3.6.5 Base Joint:

Total resistive torque at base joint = T
1g
 + T
1i
= 0.0304N.m or 0.3040kg.cmThus a Hitec
®
 HS-422 servo with a torque rating of 3.30kg.cm at 4.8volts wasselected to provide the torque needed at the joint location.The properties of the selected servos are highlighted in Table 3.2 while their picturesare shown in Figure 3. 17.
,9 Se$*o Cont$olle$ Sele!t(on
A servo motor is controlled by sending a series of pulses to it. This is called PulseWidth Modulation (PWM) signal. A pulse is sent to the servo every 20 milliseconds.Depending on the pulse width (duration of the pulse), the motor spline or shaft movesto a position within a 180-degree range. For a hitec
®
 servo, a 0.9 millisecond (900µs)pulse moves the motor to 0 degrees, a 2.1 millisecond (2100 µs) pulse moves it to 180degrees. Any pulse between 900µs and 2100µs moves the motor to a positionproportionally between 0 and 180 degrees (Sullivan and Igoe, 2004).A servo controller is a circuit arrangement that generates the PWM signals that controlthe servo motors based on instructions from a micro-controller or a computer.

## References

Adebola, S. O. (2012).
'Design of an improvised robot arm system'.
 BSc. thesis,Obafemi Awolowo University, Ile-Ife.Adekoya, A. A. (2001).
Fuzzy Control Design of a Robotic Arm.
 BSc. Thesis,Obafemi Awolowo University, Department of Mechanical Engineering, Ile- Ife.Adhikari, U., Islam, M. M., Noser, J., & Puliafico, K. (2010).
'Elderly Assist Robot'.
 Worcester Polytechnic Institute, Worcester.Akinwale, O. B. (2011).
'Development of a robust ILab platform for conductingrobotic arm experiments'. M.Sc. thesis.
 MSc. Thesis, Obafemi AwolowoUniversity, Electronic and Electrical Engineering, Ile-Ife.Angelo, J. A. (2007).
 Robotics: A Reference Guide to the New Technology.
 Westport:Greenwood Press.Benenson, W., Harris, J. W., Stöcker, H., & Lutz, H. (2006).
 Handbook of Physics.
 New York: Springer Publishing.Blackmore, M., Furniss, J., & Ochsner, S. (2009).
'5 DOF Robotic Arm'.
 Poland StateUniversity, Embedded Robotics, Poland.Boedeker.com. (2013).
 Acrylic PMMA (Polymethyl-Methacrylate) Specifications
.Boedeker Plastics, Inc.: http://www.boedeker.com/acryl_p.htm. AccessedAugust 19, 2013.Carlson, M., Donley, E., Graf, K., & Jones, T. (2013).
 Helping Hand : Senior DesignFinal Documentation.
 Orlando: University of Central Florida.Chen, C., Huang, H., & Wan, T. (2006).
'Omnidirectional Mobile Home Care Robot'.
 National Chung-Hsing University, Department of Electrical Engineering,Taichung.Corke, P. (2011).
 Robotics, Vision and Control Fundamental Algorithms in MATLAB.
 (B. Siciliano, O. Khatib, & F. Groen, Eds.) Berlin: Springer-Verlag







