## 1.Introduction
This document is intended to explain the connection between CodeSys-ROS-Web
in the SmartWrist. The first chapter reviews the Multithreading server and Codesys communication, the second chapter reviews the connection between Web commands to CodeSys. 
## 2.MultiThreading ROS server- CodeSys client 
The communication between ROS and Codesys is implemented through the TCP
sockets. The implementation of the TCP sockets is chosen based on the research
document ([ROS and CodeSys communication](https://github.com/fontyssmartwrist/smart_movement/blob/master/ROS%20and%20CodeSys%20communication%20report.pdf)))
## 2.1 MutiThreading ROS server
Multiple CodeSys clients needs to be served from ROS side at the same time. To create an illusion of multithreading program threads have being implemented.
To start the multithreading server type the command below in a terminal 

`rosrun smart_movement server_threading_pool_meee.py `


Multiple CodeSys clients needs to be served from ROS side at the same time.To create an illusion of multithreading program threads have being implemented. To work with threads in python, the **threading** module has being used. It provides simple and well documented API to create multiple threads in the program. Creating a thread
requires resources from the process, multiple threads in one process means less resources to each thread which can affect the performance of the server. To avoid this problem, the threading pool was limited to four worker threads at a time.

A **protocol** was developed for the communication between the clients and the server.
![c](https://github.com/fontyssmartwrist/smart_movement/blob/master/ROS_Codesys_client.png)

As shown in figure3, the CodeSys has three TCP clients:

**1) Read client:​ To receive waypoints from Moveit, receive status commands (Change**
**speed, Brake, Start, Stop) from the web client**.

**2) Info client​ : Send the status of the SmartWrist(Speed information, Brakes ON/OFF)**
**to the html web client.**

**3) Write client​ : Send the encoder data to the ROS server.**

For the ROS server to distinguish between the clients, a communication protocol was developed, where each client sends after establishing a TCP communication **Read** or **Write** or **Info** to the ROS server as shown in the flowchart.
Done signal is sent from Codesys client to the ROS server, to ensure that SmartWrist has reached the final waypoint. After receiving the Done signal, the ROS server goes to the listening state for new waypoints coming from Moveit. The encoder data is published to the /goal_reached topic to be visualized in the HTML web client.

To read more about this topic please refer to [Web_ROS_CodeSys_Report](https://github.com/fontyssmartwrist/smart_movement/blob/master/Web_ROS_CodeSys_Report.pdf)






***
[Next: Getting started](https://github.com/fontyssmartwrist/smart_movement/wiki/Getting-started)

[Previous: Controlling with Python](https://github.com/fontyssmartwrist/smart_movement/wiki/Controlling-with-Python)



***
