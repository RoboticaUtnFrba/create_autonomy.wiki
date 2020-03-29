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
export RVIZ=true
export RVIZ_CONFIG=navigation
# Specify only 1 robot (optional)
export NUM_ROBOTS=1
# Select the laser that the robot is using
export LASER=astra
# Open the simulation in a maze environment
roslaunch ca_gazebo create_maze.launch
# Send a goal with move_base
# Specify the pose (x, y, yaw)
roslaunch ca_move_base send_goal.launch x:=0 y:=0 Y:=0
```

### Real robot

```bash
# Run driver
LASER=astra roslaunch ca_bringup minimal.launch
# Start navigation stuff
LASER=astra roslaunch ca_slam depthimage_to_laserscan.launch
LASER=astra roslaunch ca_slam slam_gmapping.launch ns:=create
# Debugging
rviz -d src/create_autonomy/ca_tools/rviz/navigation.rviz
# Move robot with keyboard teleop
rosrun ca_tools key_teleop.py __ns:=create
```

***

## cartographer

```bash
# TODO
```