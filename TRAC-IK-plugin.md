To improve the speed of the inverse kinematic calculations without losing precision, a couple of inverse kinematic solvers were tried. The best results were reached by using TRAC-IK kinematics solver, which became part of the MoveIt! at the ROS Indigo/Jade distribution. It lowered the calculation time to average around 20 ms. Also the the Cartesian error distance was with 10^-5 well within spec. It is also solved the problem of having to use the  position_only_ik having to be set to true. Because with this kinematic solver all of the variations on setting a target work without change config files and relaunching the package. For ROS kinetic it is required to install the solver with the following command line:

`sudo apt-get install ros-kinetic-trac-ik-kinematics-plugin`

More information on TRAC-IK can be found at: [http://wiki.ros.org/trac_ik](http://wiki.ros.org/trac_ik).

***
[Next: Getting started](https://github.com/fontyssmartwrist/smart_movement/wiki/Getting-started)

[Previous: Controlling with Python](https://github.com/fontyssmartwrist/smart_movement/wiki/Controlling-with-Python)