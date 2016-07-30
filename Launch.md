This wiki page provides some information about launching package's software.

## Launching software from robotino\_config and stage\_config branches

For launching software which is intended to use with the [Stage simulator](http://wiki.ros.org/stage_ros) and the [Robotino](http://www.festo-didactic.com/int-en/learning-systems/education-and-research-robots-robotino/the-complete-robotino-package.htm?fbid=aW50LmVuLjU1Ny4xNy4xOC44NTguNDc1Ng) you just have to follow instructions from the [Home](https://github.com/red-itmo/box_finder/wiki) page of this wiki. No extra actions are required.

## Launching software from the master branch

For launching package's software using [Kuka Youbot](http://www.kuka-robotics.com/en/products/education/youbot/) you for example have to follow these steps:

* Run master on your machine:

    ```
    roscore
    ```

* Make the ROS\_MASTER\_URI variable on the Youbot be equal to your machine's IP:

    ```
    ROS_MASTER_URI=http://your_machine_ip:11311
    ```

* Launch suitable *.launch file from [youbot\_drive\_ros\_interface](https://github.com/youbot/youbot_driver_ros_interface) on the Youbot. For example:

    ```
    roslaunch youbot_driver_ros_interface youbot_driver.launch
    ```

* Launch hokuyo\_node on the Youbot. For example using [youbot\_navigation\_common](https://github.com/youbot/youbot_navigation) package:

    ```
    roslaunch youbot_navigation_common base_front_hokuyo_node.launch
    ```

* Launch needed file from the box\_finder package on your machine. For example: 

    ```
    `rospack find box_finder`/launch/full_system.sh
    ```

Some of these steps are shown in the [video](https://www.youtube.com/user/itmo4robots/videos).
