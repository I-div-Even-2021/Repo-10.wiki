 
# Pick and Place bot model 
![](https://s3-ap-southeast-1.amazonaws.com/assets.skyfilabs.com/images/displaypictures/rf-controlled-pick-and-place-robot-vehicle.jpg)
[1]

## Types of robotic arms

A robotic arm is a type of mechanical arm, usually programmable, with similar functions to a human arm; the arm may be the sum total of the mechanism or may be part of a more complex robot. The links of such a manipulator are connected by joints allowing either rotational motion (such as in an articulated robot) or translational (linear) displacement.

(<a href="url"><img src="https://github.com/I-div-Even-2021/Repo-10/blob/main/WhatsApp%20Image%202021-06-16%20at%205.34.45%20PM.jpeg?raw=true" align="left" height="400" width="400" ></a>) (<a href="url"><img src="https://github.com/I-div-Even-2021/Repo-10/blob/main/WhatsApp%20Image%202021-06-16%20at%205.29.37%20PM.jpeg?raw=true" align="left" height="400" width="400" ></a>)

(<a href="url"><img src="https://github.com/I-div-Even-2021/Repo-10/blob/main/WhatsApp%20Image%202021-06-16%20at%205.54.14%20PM(2).jpeg?raw=true" align="left" height="400" width="400" ></a>) (<a href="url"><img src="https://github.com/I-div-Even-2021/Repo-10/blob/main/WhatsApp%20Image%202021-06-16%20at%205.54.14%20PM.jpeg?raw=true" align="left" height="400" width="400" ></a>)

Cartesian robot / Gantry robot: Used for pick and place work, application of sealant, assembly operations, handling machine tools and arc welding. It is a robot whose arm has three prismatic joints, whose axes are coincident with a Cartesian coordinator.

SCARA robot: Used for pick and place work, application of sealant, assembly operations and handling machine tools. This robot features two parallel rotary joints to provide compliance in a plane.

Collaborative robot / Co bot: Co bot applications contrast with traditional industrial robot applications in which robots are isolated from human contact. Co bot safety may rely on lightweight construction materials, rounded edges, an the inherent limitation of speed and force, or on sensors and software that ensures safe behavior.

Polar robot: Used for handling machine tools, spot welding, die casting, fettling machines, gas welding and arc welding. It is a robot whose axes form a polar coordinate system.



### Components required:

1. AT89S52 microcontroller:
  

AT89S52 image [2] 
![](https://5.imimg.com/data5/DW/IY/SW/SELLER-53963638/28-pin-pic-microcontroller-500x500.jpg)

(Microcontroller: A microcontroller is an integrated circuit (IC) device used for controlling other portions of an electronic system, usually via a microprocessor unit (MPU), memory, and some peripherals. These devices are optimized for embedded applications that require both processing functionality and agile, responsive interaction with digital, analogue, or electromechanical components.
Source: https://www.allaboutcircuits.com/technical-articles/what-is-a-microcontroller-introduction-component-characteristics-component/ )

2. L293D high-current half drivers:

![](https://www.techtonics.in/image/cache/catalog/wp-content/Openkart%20New%20Product/l293d-motor-driver-ic-tech1414-8227-2-550x550.jpg)

 L293D image [3]

The L293 and L293D devices are quadruple high-current half-H drivers. The L293 is designed to provide bidirectional drive currents of up to 1 A at voltages from 4.5 V to 36 V. The L293D is designed to provide bidirectional drive currents of up to 600-mA at voltages from 4.5 V to 36 V. 

3. DC motor:

![](https://5.imimg.com/data5/KA/HR/MY-8716310/rs-775-7000rpm-12v-dc-motor-500x500.jpeg)

DC motors image [4]

They supply power for the movement of the arms. 

4. RF module:
 
![](https://5.imimg.com/data5/NL/SV/MY-11936130/rf-transmitter-500x500.jpg)

RF module image [5]

An RF module (short for radio-frequency module) is a (usually) small electronic device used to transmit and/or receive radio signals between two devices

5. End Effector

![](https://hackaday.com/wp-content/uploads/2021/01/DIY-Arduino-Robot-Arm-Controlled-by-Hand-Gestures-_-Full-Tutorial-24-41-screenshot.png)
  
End effector image [6]

In robotics, an end effector is the device at the end of a robotic arm, designed to interact with the environment

6.Ultrasonic senors

![](https://5.imimg.com/data5/QM/IE/MY-54265201/ultrasonic-sensor-500x500.jpg)

HC-SR04 sensor

An ultrasonic sensor is an electronic device that measures the distance of a target object by emitting ultrasonic sound waves, and converts the reflected sound into an electrical signal

7. Piezo Buzzer

![](https://5.imimg.com/data5/SELLER/Default/2020/11/QJ/BZ/MK/37611021/buzzer-500x500.jpg)

Piezo buzzers are simple devices that can generate basic beeps and tones.  They work by using a piezo crystal, a special material that changes shape when voltage is applied to it

8.LEDs

![](https://oscarliang.com/ctt/uploads/2011/11/5-led.jpg)

LEDs are used to indicate the completion of tasks, on / off. 

9.ARDUINO UNO:

![[13] Arduino UNO](https://upload.wikimedia.org/wikipedia/commons/3/38/Arduino_Uno_-_R3.jpg)

The Arduino Uno is an open-source microcontroller board based on the Microchip ATmega328P microcontroller and developed by Arduino.cc. The board is equipped with sets of digital and analog input/output (I/O) pins that may be interfaced to various expansion boards (shields) and other circuits. The board has 14 digital I/O pins (six capable of PWM output), 6 analog I/O pins, and is programmable with the Arduino IDE (Integrated Development Environment), via a type B USB cable.

10.BreadBoard [15]

![[15]](https://www.roboelements.com/wp-content/uploads/2017/08/400-Point-Solderless-Prototype-Breadboard.jpg.webp)

A breadboard is a rectangular plastic board with a bunch of tiny holes in it. These holes let you easily insert electronic components to prototype


Software requirements:

C, C++.

| Sl no. | Electrical component            | Mechanical component | Mechanism                                                                                                     | links                                                                                                           |
|--------|---------------------------------|----------------------|---------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| 1.     | AT89S52 microcontroller         |                      | a low power, high performance CMOS 8-bit microcontroller with 8k bytes of in-system programmable flash memory | https://www.skyfilabs.com/project-ideas/pick-and-place-robot-vehicle                                            |
| 2.     | L293D high-current half drivers |                      | provides bidirectional drive currents of upto 600-MA at voltage ranging from 4.5V to 36V                      | https://www.skyfilabs.com/project-ideas/pick-and-place-robot-vehicle                                            |
| 3.     |                                 | DC motor             | converts electrical energy to mechanical energy.                                                              | https://www.skyfilabs.com/project-ideas/pick-and-place-robot-vehicle                                            |
| 4.     | RF module                       |                      | It receives the signals from the user and controls the actuation of the robot accordingly.                    | https://www.skyfilabs.com/project-ideas/pick-and-place-robot-vehicle                                            |
| 5.     |                                 | End effector         | facilitates the gripping or handling objects                                                                  | https://www.skyfilabs.com/project-ideas/pick-and-place-robot-vehicle                                            |
| 6.     | Ultrasonic sensor               |                      | It senses the obstacles.                                                                                      | http://www.robotplatform.com/knowledge/sensors/types_of_robot_sensors.html                                      |
| 7.     | Buzzer                          |                      | Produces beep                                                                                                 | https://www.indiamart.com/proddetail/piezo-5-12v-dc-buzzer-sounder-for-electronics-22852011855.html?pos=5&pla=n |
| 8.     | LEDs                            |                      | It produces light, useful for indication.                                                                     | https://oscarliang.com/use-led-in-robot-projects/                                                               |
| 9.     | Arduino UNO                     |                      | It is used to read input and give output.                                                                     | https://en.wikipedia.org/wiki/Arduino_Uno                                                                       |
| 10.    | Bread Board                     |                      | it helps to connect components in a circuit                                                                   | https://learn.sparkfun.com/tutorials/how-to-use-a-breadboard/all                                                |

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


