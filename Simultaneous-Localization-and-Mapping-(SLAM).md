The following page covers how to run SLAM using different algorithms with both the simulator (Gazebo) and the real robot:

- [`slam_gmapping`](http://wiki.ros.org/slam_gmapping)
- [`cartographer`](http://wiki.ros.org/cartographer)

***

## slam_gmapping

### Gazebo

`slam_gmapping` only works with one robot simultaneously.

```bash
# slam option runs slam_gmapping
export LOCALIZATION=slam
# Open RViz with navigation.rviz
export RVIZ_CONFIG=navigation
# Specify only 1 robot (optional)
export NUM_ROBOTS=1
# Select the laser that the robot is using
export LASER=astra
# Open the simulation in a maze environment
roslaunch ca_gazebo create_maze.launch
```

### Real robot

```bash
# Set the robot unique identifier
export ID=1
# Run cartographer in mapping mode
export LOCALIZATION=slam
# Select sensor type
export LASER=astra
# Run driver
LASER=astra roslaunch ca_bringup complete.launch
# Debugging
export RVIZ_CONFIG=navigation
roslaunch ca_tools rviz.launch
# Move robot with keyboard teleop
roslaunch ca_tools keyboard_teleop.launch
```

***

## cartographer

```bash
# TODO
```