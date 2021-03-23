The following page covers how to run planning and [navigation](http://wiki.ros.org/navigation) algorithms with both the simulator (Gazebo) and the real robot.

- [Navigation architectures](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Planning-and-navigation#navigation-architectures)
- [Planners](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Planning-and-navigation#planners)
- [Control system](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Planning-and-navigation#control-system)

# Navigation architectures

These two architectures are in charge of receiving velocity commands and orchestrate the planners and robot information to generate collision-free and smooth trajectories to the goal.

- [`move_base`](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Planning-and-navigation#move_base)
- [`move_base_flex`](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Planning-and-navigation#move_base_flex)

***

## [move_base](http://wiki.ros.org/move_base)

`move_base` runs automatically so you only need to send goals and the robot will try to reach them.

### Gazebo

```bash
export LOCALIZATION=amcl
export RVIZ=true
export LASER=rplidar
roslaunch ca_gazebo create_house.launch
# Send a goal with move_base
# Specify the pose (x, y, yaw)
roslaunch ca_move_base send_goal.launch x:=0 y:=0 Y:=0
```

### Notes

Using RViz, test that the robot can navigate when sending a goal to `create1/move_base_simple/goal`.

***

## [move_base_flex](http://wiki.ros.org/move_base_flex)

### Gazebo

```bash
export LOCALIZATION=amcl
export RVIZ=true
export LASER=rplidar
export NAVIGATION=mbf
roslaunch ca_gazebo create_house.launch
```

# Planners

In order to select planners you have [several options](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Launching-options):

```bash
export GLOBAL_PLANNER=navfn
export LOCAL_PLANNER=dwa
```

## Global planners

- [Carrot](http://wiki.ros.org/carrot_planner)
- [GBP](http://wiki.ros.org/global_planner)
- [Jump Point Search](https://github.com/eborghi10/jps_global_planner)
- [Navfn (Dijkstra)](http://wiki.ros.org/navfn)
- [Search-Based Planning Library (SBPL)](http://wiki.ros.org/sbpl)

## Local planners

- [Dynamic-Window Approach (DWA)](http://wiki.ros.org/dwa_local_planner)
- [Timed Elastic Band (TEB)](http://wiki.ros.org/teb_local_planner)
- Trajectory Rollout

# Control system

Our control system is based on Kobuki's.

![Kobuki Control System](https://docs.google.com/drawings/pub?id=1AP_T-5yWtVKxe981M7h8I9Paxd8gfzGIqvLZEudCG9k&w=750&h=1091)

More information can be found [here](http://wiki.ros.org/kobuki/Tutorials/Kobuki%27s%20Control%20System#Control_System_Concept).