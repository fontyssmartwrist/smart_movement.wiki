For Moveit to generate the trajectory it needs to be update with current position of each motor. 
The laser is controlled by Dynamixel motor that is controlled by ROS 
The other motors are controlled by the Codesys 
A **JointState** message is contrusted in the **server_threading_pool_meee** node and published to **/codesys_encoder** topic , the data read from the Dynamixel motor is read on another node and published to **/dynamix_encoder** topic to construct a new JointState message and publish it **move_it** 

to run this node. enter the below command in a terminal 

`rosrun smart_mouvement encoderdata_moveit.py`

the `web_moveit_coordinate_node node` must be running as well 