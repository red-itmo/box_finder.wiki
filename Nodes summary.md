This page gives general information about _automapping_, _move\_to\_table_ and _exploration\_server_ nodes.
More detailed description of these nodes' work is available from [Automapping](https://github.com/red-itmo/box_finder/wiki/Automapping) and [Move to table](https://github.com/red-itmo/box_finder/wiki/Move-to-table) pages of this wiki.
## Automapping

### Published topics
* cmd_vel ([geometry\_msgs/Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html))

    To this topic the node sends velocity commands which make the robot rotating in place or stop it.

### Services called
* get\_goal\_at\_map ([box_finder/GetGoal](https://github.com/red-itmo/box_finder/blob/master/srv/GetGoal.srv))

    Using this service the node receives a new goal for the robot from the _exploration\_server_ node.

* move\_base\_node/make\_plan ([nav\_msgs/GetPlan](http://docs.ros.org/api/nav_msgs/html/srv/GetPlan.html))

    The node calls this service for asking the [move\_base](http://wiki.ros.org/move_base) to make a path from a current robot's pose to a goal which was received from _exploration\_server_ node.

### Parameters
* ~safe\_distance (double, default: 0.5)

    The distance (in meters) to which the robot does not reach the goal which was obtained from _exploration\_server node using "get\_goal\_at\_map" service.

* ~tolerance (double, default: 0.1)

    The value of this param is internally used by the node as the "tolerance" param in request messages which it sends to the "move\_base\_node/make\_plan" service.

* ~map_name (string, default: "~/map")

    The name of the map which was done by the robot. Internally in the node it is used as a [map\_saver's](http://wiki.ros.org/map_server) argument in the command: ``rosrun map_server map_saver -f map_name``

* ~pose\_params\_file\_name (string, default: "~/init_pose.yaml")

    The full name of the file to which the node (just before the end of its execution) writes current robot's coordinates (x, y and yaw) in the "map" frame.

* ~rotational\_speed (double, default: 0.5)

    The robot's speed (in rad/s) during the rotations which it makes in the beginning of _automapping_ node's work.

## Exploration\_server
### Services
* get\_goal\_at\_map ([box_finder/GetGoal](https://github.com/red-itmo/box_finder/blob/master/srv/GetGoal.srv))

    Using this service the node receives a current robot's position from the _automapping_ node and send a new goal for the robot to the latter.

### Services called
* dynamic\_map ([nav\_msgs/GetMap](http://docs.ros.org/api/nav_msgs/html/srv/GetMap.html))

    Using this service the node obtains a map of the environment from the [gmapping](http://wiki.ros.org/gmapping).

### Parameters
* ~region\_size (int, default: 21)

    The size (in number of pixels) of the square region which surrounds a checked pixel. This parameter is used by the node during finding of white-grey frontiers.

* ~initial_radius (double, default: 1.5)

    The node doesn't send to the _automapping_ goals that are closer to the robot than the value of this parameter. The parameter's value is in meters.

*  ~white_perc (double, default: 40.0)

    The percentage of white cells. This parameter is used by the node during finding of white-grey frontiers.

* ~grey_perc (double, default: 45.0)

    The percentage of grey cells. This parameter is used by the node during finding of white-grey frontiers.

* ~black_perc (double, default: 10.0)

    The percentage of black cells. This parameter is used by the node during finding of white-grey frontiers. 

* ~delta (double, default: 0.1)

    The node doesn't send to the _automapping_ goals that are closer to any of "excluded goals" than the value of this parameter. "Excluded goals" are some goals that the _automapping_ node sends to the _exploration\_node_ when the former calls "get\_goal\_at\_map" service. The parameter's value is in meters.

## Move\_to\_table
### Published topics
* cmd\_vel ([geometry\_msgs/Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html))

    To this topic the node sends velocity commands which will stop the robot when it achieves a needed pose near found table.

* pose\_near\_table ([geometry\_msgs/PoseStamped](http://docs.ros.org/api/geometry_msgs/html/msg/PoseStamped.html))

    To this topic the node sends the pose near the table to which the robot will go.

### Services called

* static\_map ([nav\_msgs/GetMap](http://docs.ros.org/api/nav_msgs/html/srv/GetMap.html))

    Using this service the node gets a map of the environment from the [map\_server](http://wiki.ros.org/map_server).

### Parameters

* ~distance\_to\_table (double, default: 0.5)

    When a robot come to a box, the distance (in meters) between them will be equal to a value of this parameter.

* ~angle\_with\_table (double, default: 0.0)

    When a robot come to a box, the angle (in radians) between them will be equal to a value of this parameter.
  
* ~table\_width (double, default: 0.5)

    True width (in meters) of box which must be found.

* ~table\_length (double, default: 0.5)

    True length (in meters) of box which must be found.

* ~max\_size\_error (double, default: 0.05)

    The possible error (in meters) of two latter parameters.
