The communication between the web client and ROS is done through rosbridge that is explained in detail [Web_ROS_CodeSys_Report](https://github.com/fontyssmartwrist/smart_movement/blob/master/Web_ROS_CodeSys_Report.pdf).

The HTML web client commands (update speed, get robot status, start, stop) do not
require a continuous data stream, thus services where used instead of topics.