<head>
<strong>Instruction to this small project:</strong>
</head>
<br /><br /><li class=""><a>You need:</a></li> 
1.two computers: 1 computer as robot which running the roscore, 1 computer as the remote pc which giving the command to the robot via wifi.(following we call the PC1 always robot, and PC2 always PC)
<br />2.a net-router,a arduino and a neoPixel led.<br /><br />

<li class=""><a>The Function of the project:</a></li> 
This simple project aims to construct the simplest structure of the network of Kamaro's real robot. PC can via wifi remote control the robot, the robot can control the led through the serial com.<br /><br />

<li class=""><a>Construct of the project(under src):</a></li> 
1.catkin_pkg pc: which runs on the PC, contains the code serial of Stephan.
<br />2.catkin_pkg robot: which runs on the robot, contains the code input of Stephan.
<br />3.catkin_pkg myrobot_msgs: all the self defined message<br /><br />

<li class=""><a>STEP:(>>>)is the shell command</a></li> 
1.connect the robot and PC to a same router, better band the static ip address. Connect the robot with the Arduino and the led.
<br />2.downlaod the project to robot and PC, then catkin_make and source devel/setup.bash.
<br />3.see the ip address e.g. 192.168.1.100 on the robot(>>>ifconfig)
<br />4.PC run (>>>vim ~/.bashrc) to edit and add:
<br />&nbsp;&nbsp;&nbsp;&nbsp;
function mybtr(){
<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
export ROS_MASTER_URI=http://192.168.1.100:11311 #change to your real robot ip address,port is always 11311
<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
export ROS_IP=`ip a| sed -En 's/.*inet (addr:)?(192.([0-9]*\.){2}[0-9]*).*/\2/p'`\
       <br />&nbsp;&nbsp;&nbsp;&nbsp;}
<br />6.robot run a (>>>roscore), and run (>>>rosrun robot robot.py) to waiting for the command
<br />7.PC run (>>>mybtr) and run(>>>export | grep ROS) to check whether ROS_MASTER_URI is the address of the robot. 
<br />8.PC finally run (>>>rosrun pc pc.py) and you can input the command the same as the Stephan's code

