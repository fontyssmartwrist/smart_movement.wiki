If you want test out this MoveIt package and this commander script, please download the dependencies and for the four installation steps.


## Dependencies

[The robot model](https://github.com/fontyssmartwrist/sw_v3_description)

[MoveIt! commander ROS node](https://github.com/fontyssmartwrist/smart_movement)

[The MoveIt! package](https://github.com/fontyssmartwrist/moveit_smart_wrist)

## Installation steps

1) Install MoveIt! kinetic with the following command

`sudo apt install ros-kinetic-moveit`

2) Install MoveIt! TRAC-IK plugin with the following command

`sudo apt-get install ros-kinetic-trac-ik-kinematics-plugin`

3) Clone this project and the dependencies to your catkin's workspace src folder
4) Run catkin_make to build

## Running it

Start with running the MoveIt! package launch file with the following command in the terminal:

`roslaunch moveit_smart_wrist demo.launch`

To start the commander node:

'rosrun smart_movement web_moveit_coordinate_node.py'

Now you can use the following topics to move to the robot in RViz. Be aware that these goals need to reachable by the Fontys Smart Wrist, otherwise no path will be found.

`'/goal_smart_wrist'` for sending the whole Pose.

`'/web_goal'` for sending 5 joint angle values.

`'/web_leveled_goal'`for going to a position while being perpendicular to the ground.

***
[Previous: TRAC-IK plugin](https://github.com/fontyssmartwrist/smart_movement/wiki/TRAC-IK-plugin)
