## 1.Introduction
This document is intended to explain the connection between CodeSys-ROS-Web
in the SmartWrist. The first chapter reviews the Multithreading server and Codesys communication, the second chapter reviews the connection between Web commands to CodeSys. 
## 2.MultiThreading ROS server- CodeSys client 
The communication between ROS and Codesys is implemented through the TCP
sockets. The implementation of the TCP sockets is chosen based on the research
document (ROS and CodeSys communication). To read the document https://github.com/fontyssmartwrist/smart_movement/blob/master/ROS%20and%20CodeSys%20communication%20report.pdf
## 2.1 MutiThreading ROS server
Multiple CodeSys clients needs to be served from ROS side at the same time. To create an illusion of multithreading program threads have being implemented.
To start the multithreading server type the command below in a terminal 

  rosrun smart_mouvement server_threading_pool_meee.py
1) Install MoveIt! kinetic with the following command

	sudo apt install ros-kinetic-moveit

   2) Install MoveIt! TRAC-IK plugin with the following command

 1) Install MoveIt! kinetic with the following command

	sudo apt install ros-kinetic-moveit

   2) Install MoveIt! TRAC-IK plugin with the following command





***
[Next: Getting started](https://github.com/fontyssmartwrist/smart_movement/wiki/Getting-started)

[Previous: Controlling with Python](https://github.com/fontyssmartwrist/smart_movement/wiki/Controlling-with-Python)


