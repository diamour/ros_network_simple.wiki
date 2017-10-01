Instruction to this small project:

You need:
1.two computers: 1 computer as robot which running the roscore, 1 computer as the remote pc which giving the commend to the robot via wifi.(following we call the PC1 always robot, and PC2 always PC)\n
2.a net-router,a arduino and a neoPixel led.

The Function of the project:
This simple project aims to construct the simplest structure of the network of Kamaro's real robot. PC can via wifi remote control the robot, the robot can control the led through the serial com.

Construct of the project(under src):
1.catkin_pkg pc: which runs on the PC, contains the code serial of Stephan.
2.catkin_pkg robot: which runs on the robot, contains the code input of Stephan.
3.catkin_pkg myrobot_msgs: all the self defined message

STEP:(>>>)is the shell commend
1.connect the robot and PC to a same router, better band the static ip address. Connect the robot with the Arduino and the led.
2.downlaod the project to robot and PC, then catkin_make and source devel/setup.bash.
3.see the ip address e.g. 192.168.1.100 on the robot(>>>ifconfig)
4.PC run (>>>vim ~/.bashrc) to edit and add:
      function mybtr(){
          export ROS_MASTER_URI=http://192.168.1.100:11311 #change to your real robot ip address,port is always 11311
          export ROS_IP=`ip a| sed -En 's/.*inet (addr:)?(192.([0-9]*\.){2}[0-9]*).*/\2/p'`\
       }
6.robot run a (>>>roscore), and run (>>>rosrun robot robot.py) to waiting for the commend
7.PC run (>>>mybtr) and run(>>>export | grep ROS) to check whether ROS_MASTER_URI is the address of the robot. 
8.PC finally run (>>>rosrun pc pc.py) and you can input the commend the same as the Stephan's code

