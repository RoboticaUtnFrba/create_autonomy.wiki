The following page covers how to run planning and [navigation](http://wiki.ros.org/navigation) algorithms with both the simulator (Gazebo) and the real robot:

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

## Planners

In order to select planners you have [several options](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Launching-options):

```bash
export GLOBAL_PLANNER=navfn
export LOCAL_PLANNER=dwa
```

## Notes

Using RViz, test that the robot can navigate when sending a goal to `create1/move_base_simple/goal`.