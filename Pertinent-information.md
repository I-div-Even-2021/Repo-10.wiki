 
# Pick and Place bot model 
![](https://s3-ap-southeast-1.amazonaws.com/assets.skyfilabs.com/images/displaypictures/rf-controlled-pick-and-place-robot-vehicle.jpg)
[1]
Components required:
1. AT89S52 microcontroller:
  
AT89S52 image [2] 
![](https://www.microchip.com/_images/products/medium/7fc023875a105e75b20d499bceda6d51.png) 

(Microcontroller: A microcontroller is an integrated circuit (IC) device used for controlling other portions of an electronic system, usually via a microprocessor unit (MPU), memory, and some peripherals. These devices are optimized for embedded applications that require both processing functionality and agile, responsive interaction with digital, analogue, or electromechanical components.
Source: https://www.allaboutcircuits.com/technical-articles/what-is-a-microcontroller-introduction-component-characteristics-component/ )

2. L293D high-current half drivers:

![](https://robu.in/wp-content/uploads/2015/10/IMG_7268.jpg)

 L293D image [3] 

3. DC motor:

![](https://secureservercdn.net/160.153.138.219/00c.93d.myftpupload.com/wp-content/uploads/2020/06/2.png) 
DC motors image [4]

4. RF module:
 
![](https://robu.in/wp-content/uploads/2016/05/FS1000A-433mHz-Tx-Rx-RF-Radio-Module-ROBU.IN_.jpg)
RF module image [5]

5. End Effector

![](https://roboticsandautomationnews.com/wp-content/uploads/2019/09/weiss-gripper-3-copy.jpg)
  
End effector image [6]
Software requirements:
Keil Uvision 3 software and Embedded C language.
|     Sl no.    	|     Electrical   component               	|     Mechanical   component    	|     Mechanism                                                                                                            	|     links                                                                      	|
|---------------	|------------------------------------------	|-------------------------------	|--------------------------------------------------------------------------------------------------------------------------	|--------------------------------------------------------------------------------	|
|     1.        	|     AT89S52   microcontroller            	|                               	|     a low power,   high performance CMOS 8-bit microcontroller with 8k bytes of in-system   programmable flash memory    	|     https://www.skyfilabs.com/project-ideas/pick-and-place-robot-vehicle       	|
|     2.        	|     L293D   high-current half drivers    	|                               	|     provides   bidirectional drive currents of upto 600-MA at voltage ranging from 4.5V to   36V                         	|     https://www.skyfilabs.com/project-ideas/pick-and-place-robot-vehicle       	|
|     3.        	|                                          	|     DC motor                  	|     converts   electrical energy to mechanical energy.                                                                   	|     https://www.skyfilabs.com/project-ideas/pick-and-place-robot-vehicle       	|
|     4.        	|     RF module                            	|                               	|     It receives   the signals from the user and controls the actuation of the robot   accordingly.                       	|     https://www.skyfilabs.com/project-ideas/pick-and-place-robot-vehicle       	|
|     5.        	|                                          	|     End effector              	|     facilitates   the gripping or handling objects                                                                       	|     https://www.skyfilabs.com/project-ideas/pick-and-place-robot-vehicle       	|


Estimated Cost:
1.	AT89S52 microcontroller : 88.26 Rs; [7] 
2.	L293D high-current half drivers: 135 Rs + GST; [8]
3.	RF module: 59 Rs + GST; [9]

Citations:

[1].https://s3-ap-southeast-1.amazonaws.com/assets.skyfilabs.com/images/displaypictures/rf-controlled-pick-and-place-robot-vehicle.jpg

[2].https://www.microchip.com/_images/products/medium/7fc023875a105e75b20d499bceda6d51.png

[3].https://robu.in/wp-content/uploads/2015/10/IMG_7268.jpg
 
[4].https://secureservercdn.net/160.153.138.219/00c.93d.myftpupload.com/wp-content/uploads/2020/06/2.png

[5].https://robu.in/wp-content/uploads/2016/05/FS1000A-433mHz-Tx-Rx-RF-Radio-Module-ROBU.IN_.jpg

[6].https://roboticsandautomationnews.com/wp-content/uploads/2019/09/weiss-gripper-3-copy.jpg

[7].https://www.iodparts.com/part/at89s52-24au

[8].https://www.electronicscomp.com/l293d-motor-driver-board

[9].https://compoindia.com/product/315mhz-rf-transmitter-receiver-module-wireless-link-kit-for-arduino/gclid=Cj0KCQjw4v2EBhCtARIsACan3nyplu095R2u9XadTDDMAfTXcP9uN-a9C7uH35rnol-thh8esbUV5AwaAoTHEALw_wcB

## MOBILE CONTROLLED PICK AND
PLACE ROBOT USING ARDUINO
1.** INTRODUCTION**
The project aims in designing a Robot arm which is operated using bluetooth and a lso which is capable of
Picking and Placing of many objects like tea bag.
2.**HARD WARE**
**Arduino UNO R3 board **is used in this project.Arduino is a micro controller board based on AT Mega
328p.It has 14 digital input/output oins,6 analog outputs,16MHz quartz crystal,a USB connection,a power
jack,an ISCP header and a reset button.It powers with a AC-DC adapter or battery toget started.The uno
board has 1.0 of arduino softwareHC-05 module is a straightforward to use Blue tooth PP(serial port
protocol) designed for clear wireless serial affiliation setup.It van be utilized in Master Slave
configuration,making it an excellent resolutionfor wireless communication.It uses CSR Bluecore04 single
chip with CMOS technology and with Adaptive FrequencyHopping.
The **servo motor** can rotate upto 180 degree,sg and mg servo motors are used in this project it has metallic
gear,it has torque of 10 kg/cm
Red-positive,Brown-Negative


