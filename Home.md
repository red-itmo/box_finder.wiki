## Welcome to the box_finder wiki!

### Summary
The box\_finder package contains three node: _automapping_, _exploration\_server_ and _move\_to\_table_.
The first two of them working in conjunction allow a mobile robot to create a map of unknown environment.
_Move\_to\_table_ node finds a rectangular box with specified sizes on the map obtained from [map\_server](http://wiki.ros.org/map_server) and sends a mobile robot to come to specified pose near it.

More information about the work of these nodes can be found in [Automapping](https://github.com/red-itmo/box_finder/wiki/Automapping) and [Move to table](https://github.com/red-itmo/box_finder/wiki/Move-to-table) pages of this wiki.
Lists of their params, required topics and etc in ros.wiki's style are available at [Nodes summary](https://github.com/red-itmo/box_finder/wiki/Nodes-summary).

### Launch
_Automapping_ and _exploration\_server_ nodes are launched with automapping.launch, _move\_to\_table_ - with move\_to\_table.launch.
Сonsequentially these files are launched with full_system.sh.

Some extra information about running package software is given at [Launch](https://github.com/red-itmo/box_finder/wiki/Launch) wiki page.

