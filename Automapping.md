This wiki page contains description of working process of _automapping_ and _exploration\_server_ nodes.
Additional information about their params, which are shown in bold in the text below, is available at [Nodes summary](https://github.com/red-itmo/box_finder/wiki/Nodes-summary).

### Algorithm
When _automapping_ and _exploration\_server_ nodes work in conjuction, they follow this algorithm:

1. The _automapping_ node determines current robot's position in the "map" frame using the standard [tf::Listener](http://wiki.ros.org/tf/Tutorials/Writing%20a%20tf%20listener%20(C%2B%2B)).
2. The _automapping_ node sends this information and possibly list of some excluded\_goals (see below) to the _exploration\_server_ node through "get\_goal\_at\_map" service and starts waiting for an answer.
3. The _exploration\_server_ node receives the request from _automapping_ node.
4. The _exploration\_server_ node gets the map of an environment using the [dynamic\_map](http://wiki.ros.org/gmapping) service.
5. The _exploration\_server_ node finds the closest to robot pixel of the map which is located on a frontier between grey and white regions on it.
To do this the _exploration\_server_ "scans" pixels around the robot in order shown on the picture below

    ![way_of_scanner](https://github.com/red-itmo/box_finder/wiki/way_of_scanner.png)

    and checks each of them whether it lies on the frontier in the following way:
    * it counts total numbers of black (b), white (w) and grey (g) pixels in the region of **region\_size**X**region\_size** size around the checked pixel (see the picture below);

        ![region_size](https://github.com/red-itmo/box_finder/wiki/region_size.png)

    * it checks the value of this condition:

        ```cpp
        int total = region_size * region_size;
        if( (w/total*100 > white_perc) && (g/total*100 > grey_perc) && !(b/total*100 > black_perc) )
        ```

        The _exploration\_server_ node considers that the checked pixels is liyng on a frontier, if the value is true.

6. The _exploration\_server_ node checks whether the found pixel is located closer than **delta** meters to any of excluded\_goals or not.
If not, it sends pixel's coordinates in the "map" frame back to the _automapping_ node.
In the other situation it continues to search for a suitable pixel as it is described in the last item.

    Excluded\_goals are some goals that the _explorations\_server_ previously had sent to _automapping_ node, but the latter couldn't send the robot to them due to different reasons.
7. The _automapping_ node finds the path from current robot's position to the goal obtained from the _exploration\_server_ using the [make_plan](http://wiki.ros.org/move_base) service.
8. The _automapping_ node finds the closest to the goal pose of the path which is located further than **safe_distance** from the goal.
It sounds strange, so better see the image below.
The mentioned pose is shown in pink on it.

    ![safe_distance](https://github.com/red-itmo/box_finder/wiki/safe_distance.png)

9. The _automapping_ node "asks" the [move\_base](http://wiki.ros.org/move_base) to bring the robot to the pose which was found in the last item.
10. All described process repeats again.

Both mentioned nodes finish their work when _exploration\_server_ becomes unable to find a new goal (when white-grey frontiers end on the map).

At the beginning of its work (when it doesn't need the _exploration\_server_ node) the _automapping_ node also makes a robot rotating a place. It is needed for creating a map of robot's surroundings.
