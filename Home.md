Instruction to this small project:

You need:
1.two computers: 1 computer as robot which running the roscore, 1 computer as the remote pc which giving the commend to the robot via wifi.(following we call the PC1 always robot, and PC2 always PC)
2.a net-router,a arduino and a neoPixel led.

The Function of the project:
This simple project aims to construct the simplest structure of the network of Kamaro's real robot. PC can via wifi remote control the robot, the robot can control the led through the serial com.

STEP:
1.connect the robot and PC to a same router, better band the static ip address.
2.downlaod the project to robot and PC, then catkin_make and source devel/setup.bash.
3.see the ip address on the robot,(#ifconfig
