 
# Pick and Place bot model 
<a href="url"><img src="https://camo.githubusercontent.com/bc7f440a45f95e40a4eedb28a09ad85943a22ae3c33e47d7d08b175084267ce0/68747470733a2f2f73332d61702d736f757468656173742d312e616d617a6f6e6177732e636f6d2f6173736574732e736b7966696c6162732e636f6d2f696d616765732f646973706c617970696374757265732f72662d636f6e74726f6c6c65642d7069636b2d616e642d706c6163652d726f626f742d76656869636c652e6a7067" align="center" height="300" width="500" ></a>

[1]

## Types of robotic arms

A robotic arm is a type of mechanical arm, usually programmable, with similar functions to a human arm; the arm may be the sum total of the mechanism or may be part of a more complex robot. The links of such a manipulator are connected by joints allowing either rotational motion (such as in an articulated robot) or translational (linear) displacement.

<a href="url"><img src="https://github.com/I-div-Even-2021/Repo-10/raw/main/WhatsApp%20Image%202021-06-16%20at%205.34.45%20PM.jpeg?raw=true" align="center" height="300" width="300" ></a> <a href="url"><img src="https://github.com/I-div-Even-2021/Repo-10/raw/main/WhatsApp%20Image%202021-06-16%20at%205.29.37%20PM.jpeg?raw=true" align="center" height="300" width="400" ></a>

<a href="url"><img src="https://github.com/I-div-Even-2021/Repo-10/raw/main/WhatsApp%20Image%202021-06-16%20at%205.54.14%20PM(2).jpeg?raw=true" align="center" height="300" width="300" ></a> <a href="url"><img src="https://github.com/I-div-Even-2021/Repo-10/raw/main/WhatsApp%20Image%202021-06-16%20at%205.54.14%20PM.jpeg?raw=true" align="center" height="300" width="400" ></a>

Cartesian robot / Gantry robot: Used for pick and place work, application of sealant, assembly operations, handling machine tools and arc welding. It is a robot whose arm has three prismatic joints, whose axes are coincident with a Cartesian coordinator.

SCARA robot: Used for pick and place work, application of sealant, assembly operations and handling machine tools. This robot features two parallel rotary joints to provide compliance in a plane.

Collaborative robot / Co bot: Co bot applications contrast with traditional industrial robot applications in which robots are isolated from human contact. Co bot safety may rely on lightweight construction materials, rounded edges, an the inherent limitation of speed and force, or on sensors and software that ensures safe behavior.

Polar robot: Used for handling machine tools, spot welding, die casting, fettling machines, gas welding and arc welding. It is a robot whose axes form a polar coordinate system.



### Components required:

1. AT89S52 microcontroller:

<a href="url"><img src="https://camo.githubusercontent.com/e2c40e12383c561a479ab3cba0356ad2627d70bb564b24bf6eb6ccfb3e9f19a8/68747470733a2f2f352e696d696d672e636f6d2f64617461352f44572f49592f53572f53454c4c45522d35333936333633382f32382d70696e2d7069632d6d6963726f636f6e74726f6c6c65722d353030783530302e6a7067" align="center" height="300" width="300" ></a>
 
AT89S52 image [2] 

(Microcontroller: A microcontroller is an integrated circuit (IC) device used for controlling other portions of an electronic system, usually via a microprocessor unit (MPU), memory, and some peripherals. These devices are optimized for embedded applications that require both processing functionality and agile, responsive interaction with digital, analogue, or electromechanical components.
Source: https://www.allaboutcircuits.com/technical-articles/what-is-a-microcontroller-introduction-component-characteristics-component/ )

2. L293D high-current half drivers:

<a href="url"><img src="https://camo.githubusercontent.com/429358daf008eea84427db52c1067e288f27a520dd5644a0ec7bea802c1b9b4c/68747470733a2f2f7777772e74656368746f6e6963732e696e2f696d6167652f63616368652f636174616c6f672f77702d636f6e74656e742f4f70656e6b6172742532304e657725323050726f647563742f6c323933642d6d6f746f722d6472697665722d69632d74656368313431342d383232372d322d353530783535302e6a7067" align="center" height="300" width="300" ></a>

 L293D image [3]

The L293 and L293D devices are quadruple high-current half-H drivers. The L293 is designed to provide bidirectional drive currents of up to 1 A at voltages from 4.5 V to 36 V. The L293D is designed to provide bidirectional drive currents of up to 600-mA at voltages from 4.5 V to 36 V. 

3. DC motor:

<a href="url"><img src="https://camo.githubusercontent.com/0ca9658487e6c73f2c262547ce09c9a35ab3d1e0fd36d088f304f8ec8e0941b7/68747470733a2f2f352e696d696d672e636f6d2f64617461352f4b412f48522f4d592d383731363331302f72732d3737352d3730303072706d2d3132762d64632d6d6f746f722d353030783530302e6a706567" align="center" height="300" width="300" ></a>

DC motors image [4]

A DC motor is any of a class of rotary electrical motors that converts direct current electrical energy into mechanical energy. The most common types rely on the forces produced by magnetic fields. Nearly all types of DC motors have some internal mechanism, either electromechanical or electronic, to periodically change the direction of current in part of the motor.

4. RF module:

<a href="url"><img src="https://camo.githubusercontent.com/19573ebf52a0d2b6acd243221e8c93249f550cba933f527fafd7ee2924955cc3/68747470733a2f2f352e696d696d672e636f6d2f64617461352f4e4c2f53562f4d592d31313933363133302f72662d7472616e736d69747465722d353030783530302e6a7067" align="center" height="300" width="300" ></a>)

RF module image [5]

An RF module (short for radio-frequency module) is a (usually) small electronic device used to transmit and/or receive radio signals between two devices. This wireless communication may be accomplished through optical communication or through radio-frequency (RF) communication. For many applications, the medium of choice is RF since it does not require line of sight. RF communications incorporate a transmitter and a receiver. 

5. End Effector

<a href="url"><img src="https://camo.githubusercontent.com/6e47cc53e6989631a743dccddb9a095f02efbb879944966faed4db0228a053c4/68747470733a2f2f6861636b616461792e636f6d2f77702d636f6e74656e742f75706c6f6164732f323032312f30312f4449592d41726475696e6f2d526f626f742d41726d2d436f6e74726f6c6c65642d62792d48616e642d47657374757265732d5f2d46756c6c2d5475746f7269616c2d32342d34312d73637265656e73686f742e706e67" align="center" height="300" width="300" ></a>
  
End effector image [6]

In robotics, an end effector is the device at the end of a robotic arm. An end effector can be seen as the part of a robot that interacts with the work environment. This does not refer to the wheels of a mobile robot or the feet of a humanoid robot, which are not end effectors but rather part of a robot's mobility.

6.Ultrasonic senors

<a href="url"><img src="https://camo.githubusercontent.com/5d1bb4ada3218e0128598f34959aebfaa1ec9ac02ef729cdb6cf1f5546e6b4a6/68747470733a2f2f352e696d696d672e636f6d2f64617461352f514d2f49452f4d592d35343236353230312f756c747261736f6e69632d73656e736f722d353030783530302e6a7067" align="center" height="300" width="300" ></a>

HC-SR04 sensor

A sensor is a device, module, machine, or subsystem whose purpose is to detect events or changes in its environment and send the information to other electronics, frequently a computer processor. A sensor is always used with other electronics.
An ultrasonic sensor is an electronic device that measures the distance of a target object by emitting ultrasonic sound waves, and converts the reflected sound into an electrical signal

7. Piezo Buzzer

<a href="url"><img src="https://camo.githubusercontent.com/3b20875fda9741a9167729fd8afd6e898c11caad5d72c68e840d3c870acf6a88/68747470733a2f2f352e696d696d672e636f6d2f64617461352f53454c4c45522f44656661756c742f323032302f31312f514a2f425a2f4d4b2f33373631313032312f62757a7a65722d353030783530302e6a7067" align="center" height="300" width="300" ></a>

A buzzer or beeper is an audio signalling device, which may be mechanical, electromechanical, or piezoelectric (piezo for short). Typical uses of buzzers and beepers include alarm devices, timers, and confirmation of user input such as a mouse click or keystroke. Piezo buzzers are simple devices that can generate basic beeps and tones.  They work by using a piezo crystal, a special material that changes shape when voltage is applied to it

8.LEDs

<a href="url"><img src="https://camo.githubusercontent.com/155e36c5a4cc7b74cfe79bd3f69e4b0a7b05ca4ae083fac5d968eb6681c0a8f5/68747470733a2f2f6f736361726c69616e672e636f6d2f6374742f75706c6f6164732f323031312f31312f352d6c65642e6a7067" align="center" height="300" width="300" ></a>

A light-emitting diode (LED) is a semiconductor light source that emits light when current flows through it. LEDs are used to indicate the completion of tasks, on / off. To turn on an LED, the Arduino needs to send a HIGH signal to one of it's pins. To turn off the LED, it needs to send a LOW signal to the pin. You can make the LED flash by changing the length of the HIGH and LOW states.

9.ARDUINO UNO:

<a href="url"><img src="https://camo.githubusercontent.com/19644128a8fddeff25544f94fca949ac317ee4f7d8606c4cb49e8a1295fc1f0b/68747470733a2f2f75706c6f61642e77696b696d656469612e6f72672f77696b6970656469612f636f6d6d6f6e732f332f33382f41726475696e6f5f556e6f5f2d5f52332e6a7067" align="center" height="300" width="300" ></a>

The Arduino Uno is an open-source microcontroller board based on the Microchip ATmega328P microcontroller and developed by Arduino.cc. The board is equipped with sets of digital and analog input/output (I/O) pins that may be interfaced to various expansion boards (shields) and other circuits. The board has 14 digital I/O pins (six capable of PWM output), 6 analog I/O pins, and is programmable with the Arduino IDE (Integrated Development Environment), via a type B USB cable.

10.BreadBoard [15]

![[15]](https://www.roboelements.com/wp-content/uploads/2017/08/400-Point-Solderless-Prototype-Breadboard.jpg.webp)

A breadboard is a rectangular plastic board with a bunch of tiny holes in it. These holes let you easily insert electronic components to prototype

11. Servo Motor

<a href="url"><img src="https://5.imimg.com/data5/AD/IX/MY-9215569/sg-90-servo-motor-500x500.jpg" align="center" height="300" width="300" ></a>

A servomotor is a rotary actuator or linear actuator that allows for precise control of angular or linear position, velocity and acceleration. It consists of a suitable motor coupled to a sensor for position feedback. It also requires a relatively sophisticated controller, often a dedicated module designed specifically for use with servomotors. [17]

12. Wheel:

<a href="url"><img src="https://robu.in/wp-content/uploads/2015/10/Robot-Wheel-7cm-Dia.-x-4cm-Width-3.jpg" align="center" height="300" width="300" ></a>

<a href="url"><img src="https://ucpcdn.thyssenkrupp.com/_legacy/UCPthyssenkruppBACTBerco/assets.files/pictures/components-productlines/berco-track-systems/harvester_2_image_h664.jpg" align="center" height="300" width="300" ></a> [18]

Software requirements:

C, C++.

| Sl no. | Electrical component            | Mechanical component | Mechanism                                                                                                     | links                                                                                                                                       |
|--------|---------------------------------|----------------------|---------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| 1.     | AT89S52 microcontroller         |                      | a low power, high performance CMOS 8-bit microcontroller with 8k bytes of in-system programmable flash memory | https://www.skyfilabs.com/project-ideas/pick-and-place-robot-vehicle                                                                        |
| 2.     | L293D high-current half drivers |                      | provides bidirectional drive currents of upto 600-MA at voltage ranging from 4.5V to 36V                      | https://www.skyfilabs.com/project-ideas/pick-and-place-robot-vehicle                                                                        |
| 3.     | DC motor                        |                      | converts electrical energy to mechanical energy.                                                              | https://www.skyfilabs.com/project-ideas/pick-and-place-robot-vehicle                                                                        |
| 4.     | RF module                       |                      | It receives the signals from the user and controls the actuation of the robot accordingly.                    | https://www.skyfilabs.com/project-ideas/pick-and-place-robot-vehicle                                                                        |
| 5.     |                                 | End effector         | facilitates the gripping or handling objects                                                                  | https://www.skyfilabs.com/project-ideas/pick-and-place-robot-vehicle                                                                        |
| 6.     | Ultrasonic sensor               |                      | It senses the obstacles.                                                                                      | http://www.robotplatform.com/knowledge/sensors/types_of_robot_sensors.html                                                                  |
| 7.     | Buzzer                          |                      | Produces beep                                                                                                 | https://www.indiamart.com/proddetail/piezo-5-12v-dc-buzzer-sounder-for-electronics-22852011855.html?pos=5&pla=n                             |
| 8.     | LEDs                            |                      | It produces light, useful for indication.                                                                     | https://oscarliang.com/use-led-in-robot-projects/                                                                                           |
| 9.     | Arduino UNO                     |                      | It is used to read input and give output.                                                                     | https://en.wikipedia.org/wiki/Arduino_Uno                                                                                                   |
| 10.    | Bread Board                     |                      | it helps to connect components in a circuit                                                                   | https://learn.sparkfun.com/tutorials/how-to-use-a-breadboard/all                                                                            |
| 11.    | Servo motors                    |                      | Helps in rotatary motion                                                                                      | https://en.wikipedia.org/wiki/Servomotor                                                                                                    |
| 12.    |                                 | Wheels/Track system  | Helps the robot to move in desired direction.                                                                 | https://www.researchgate.net/figure/Structure-of-the-tracked-mobile-robot-22-Composition-of-the-control-hardware-The-control_fig1_276184188 |

Estimated Cost:
1.	AT89S52 microcontroller : 88.26 Rs; [10] 
2.	L293D high-current half drivers: 135 Rs + GST; [11]
3.	RF module: 59 Rs + GST; [12]
4. Arduino UNO : 999 rs + GST [14]
5. Breadboard : 65 rs + GST [15]
6. LED : 15 rs (set) [16]

Reference:

[1].https://s3-ap-southeast-1.amazonaws.com/assets.skyfilabs.com/images/displaypictures/rf-controlled-pick-and-place-robot-vehicle.jpg

[2].https://www.microchip.com/_images/products/medium/7fc023875a105e75b20d499bceda6d51.png

[3].https://robu.in/wp-content/uploads/2015/10/IMG_7268.jpg
 
[4].https://secureservercdn.net/160.153.138.219/00c.93d.myftpupload.com/wp-content/uploads/2020/06/2.png

[5].https://robu.in/wp-content/uploads/2016/05/FS1000A-433mHz-Tx-Rx-RF-Radio-Module-ROBU.IN_.jpg

[6].https://roboticsandautomationnews.com/wp-content/uploads/2019/09/weiss-gripper-3-copy.jpg

[7].http://www.robotplatform.com/knowledge/sensors/types_of_robot_sensors.html

[8].https://www.indiamart.com/proddetail/piezo-5-12v-dc-buzzer-sounder-for-electronics-22852011855.html?pos=5&pla=n

[9].https://oscarliang.com/use-led-in-robot-projects/

[10].https://www.iodparts.com/part/at89s52-24au

[11].https://www.electronicscomp.com/l293d-motor-driver-board

[12].https://compoindia.com/product/315mhz-rf-transmitter-receiver-module-wireless-link-kit-for-arduino/gclid=Cj0KCQjw4v2EBhCtARIsACan3nyplu095R2u9XadTDDMAfTXcP9uN-a9C7uH35rnol-thh8esbUV5AwaAoTHEALw_wcB

[13].https://upload.wikimedia.org/wikipedia/commons/3/38/Arduino_Uno_-_R3.jpg

[14].https://www.flipkart.com/arduino-uno-r3/p/itmehkjbvxxjr5zc

[15].https://learn.sparkfun.com/tutorials/how-to-use-a-breadboard/all

[16]. https://www.roboelements.com/product/5pcs-3mm-blue-led/?gclid=CjwKCAjw_JuGBhBkEiwA1xmbRUb5Vy53dkR5Kb0dQpRYo5AI9pwP6rwZ7pIH_EjMQd9FtO1GqzrY9hoCUWwQAvD_BwE

[17]. https://en.wikipedia.org/wiki/Servomotor

[18]. https://www.researchgate.net/figure/Structure-of-the-tracked-mobile-robot-22-Composition-of-the-control-hardware-The-control_fig1_276184188


