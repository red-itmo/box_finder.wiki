This wiki page contains description of working process of the _move\_to\_table_ node.
Additional information about the latter is available at [Nodes summary](https://github.com/red-itmo/box_finder/wiki/Nodes-summary).

### Algorithm
Working process of the _move\_to\_table_ node follows this algorithm:

1. The _move\_to\_table_ node gets map of environment using the [static_map](http://wiki.ros.org/map_server) service.
2. The _move\_to\_table_ node finds a needed box on the map.
To do this it finds any contour on the map, which can be enveloped with a rectangle, whose width (```w```) and length (```l```) satisfy the expression:
    ```
    (w - table_width < max_size_error) && (l - table_length < max_size_error)
    ```
    where **table\_width**, **table\_length** and **max_size_error** - parameters of the _move\_to\_table_ node.

    Methods, which are used by the node for this search, have descriptions on the following pages: [Canny Edge Detector](http://docs.opencv.org/2.4/doc/tutorials/imgproc/imgtrans/canny_detector/canny_detector.html#canny-detector), [Finding contours](http://docs.opencv.org/2.4/doc/tutorials/imgproc/shapedescriptors/find_contours/find_contours.html#find-contours) and [Bounding rotated boxes](http://docs.opencv.org/2.4/doc/tutorials/imgproc/shapedescriptors/bounding_rotated_ellipses/bounding_rotated_ellipses.html#bounding-rotated-ellipses).

3. The _move\_to\_table_ node "asks" the [move\_base](http://wiki.ros.org/move_base) to bring the robot to one of the poses near the found box which are shown on the picture below.
**distance\_to\_table** and **angle\_with\_table**, which are mentioned on it, - parameters of the _move\_to\_table_ node.

    ![poses_near_table](https://github.com/red-itmo/box_finder/wiki/poses_near_table.png)
