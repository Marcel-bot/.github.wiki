# Components
|Component name|Number|
|-|-|
|Raspberry PI 5|1|
|ESP 32|3|
|Arduino Nano|5?|
|GC9A01 Display|2|
|SSD1306 Display|1|
|M.A.R.C.E.L Camera Module|1|
|Visaton K 50 WP|1|
|MG996R Motor|10|
|SG90 Motor|4|
|NEMA23 Motor|2|
|TB6600 Driver|2|
|EC11 ENCODER|1|
|Buttons|4|
|MPU6050|1|
|HC-SR04|6|
|24v Battery|?|

# Raspberry PI 5
For this project, we used an 8GB Raspberry PI 5 for the processing of the robot

# M.A.R.C.E.L Camera Module
The M.A.R.C.E.L Camera Module is a DIY 3D camera and microphone array, repurposed from an old Xbox 360 Kinect. To ensure compatibility, we disassembled the Kinect, removing the base and motors, and resized the frame to fit a custom, more compact enclosure. We also made a custom adapter board to make it compatible with the Raspberry PI. This camera module serves multiple functions, including 3D scanning, depth detection, motion tracking, and audio input. We chose this module because it is the cheapest way to add a 3d depth camera to the robot.

# MG996R and SG90 Motors
The MG996R Motors are used in the arms and neck. These motors are powerful, cheap and small and the perfect choice for our robot. Each arm has 4 MG996R motors and 2 SG90 motors for the grippers, giving the arms 5 Dof(degrees of freedom). The other 2 motors are located in the robot's neck, making the robot head have 2 DoF. We chose these motors because they are easy to find, strong, cheap and light.

# NEMA23 Motors and TB6600 Drivers
The 2 NEMA23 Motors are located in the base of the robot and provide the movement of the robot. The motors are driven by the TB6600 drivers.

# Visaton K 50 WP Speaker
The Speaker provides the voice and audio output of the robot. We chose them for the clear audio quality and their use in other products for voice reproduction.

# ESP 32
We used ESP32 microcontrollers for the communication between the Raspberry Pi and the other Arduino development boards due to their high processing power compared to their arduino counterparts. Also this processing power is used to drive the two eye displays.

# Arduino Nano
The arduino Nano is used for controlling the arms, neck, base and ultrasonic sensors due to their ease of use, 5v output and cheap price. Another factor is their small footprint, taking up very little space compared to an arduino UNO.

