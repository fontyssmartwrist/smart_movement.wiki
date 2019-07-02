The communication between the web client and ROS is done through rosbridge that is explained in detail [Web_ROS_CodeSys_Report](https://github.com/fontyssmartwrist/smart_movement/blob/master/Web_ROS_CodeSys_Report.pdf).

The HTML web client commands (**update speed, get robot status, start, stop**) do not
require a continuous data stream, thus services where used instead of topics.
![ros_web_service](https://github.com/fontyssmartwrist/smart_movement/blob/master/ros_web_service.png)

To start the service node run the command below in a terminal 

`rosrun smart_movement handle_web_server.py`

***

[Previous: MultiThreading server](https://github.com/fontyssmartwrist/smart_movement/wiki/MultiThreading-server).

[Next:Combine-Encoder-data-from-Codesys-and-Dyanamixel](https://github.com/fontyssmartwrist/smart_movement/wiki/Combine-Encoder-data-from-Codesys-and-Dyanamixel)



***
