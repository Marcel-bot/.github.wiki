The robot is structured in different parts:
- Head
- Torso
- Arms
- Base

# Head
The head of the robot Moves on 2 axes, giving the head 2 DoF. The Head contains 2 Round displays, one giro and accelerometer and an ESP 32 connected trough UART.

# Torso
The torso of the robot contains the M.A.R.C.E.L Camera Module, A speaker and the servomotors for the head. The torso also contains the circuits for the connector ESP 32, the circuits for the arms and the circuit for the camera module. 

# Arms
Each arm has 5 DoF, each arm containing 6 servos.

# Base
The base is the "Leg" of the robot. In the base are located 2 nema 23 motors that provide movement. The base has 2 actuated scooter wheels and 2 pivoting wheels, making the movement like a roomba.
