The following page covers how to run SLAM using different algorithms with both the simulator (Gazebo) and the real robot:

- [`slam_gmapping`](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Simultaneous-Localization-and-Mapping-(SLAM)#slam_gmapping)
- [`cartographer`](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Simultaneous-Localization-and-Mapping-(SLAM)#cartographer)

***

## [`slam_gmapping`](http://wiki.ros.org/slam_gmapping)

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

## [`cartographer`](http://wiki.ros.org/cartographer)

**Note:** Multiple robots are not supported yet.

### Gazebo

```bash
# Run cartographer in mapping mode
export LOCALIZATION=cartographer
# Set this to true if you want to open RViz
export RVIZ=true
# Select sensor type
export LASER=rplidar
# Run gazebo in any environment (like a House)
roslaunch ca_gazebo create_house.launch
# Move around the robot using keyboard teleop
roslaunch ca_tools keyboard_teleop.launch
# Try to close loops with the robot's trajectory
# Once you are satisfied with the map, create the pbstream calling the proper service
rosservice call /write_state "filename: '<NAME>.pbstream'"
```

### Real robot

```bash
# Set the robot unique identifier
export ID=1
# Run cartographer in mapping mode
export LOCALIZATION=cartographer
# Select sensor type
export LASER=astra
# Run the real robot with the whole navigation stack
roslaunch ca_bringup complete.launch
# Debugging
export RVIZ=true
roslaunch ca_tools rviz.launch
# Move around the robot using keyboard teleop
roslaunch ca_tools keyboard_teleop.launch
# Try to close loops with the robot's trajectory
# Once you are satisfied with the map, create the pbstream calling the proper service
rosservice call /write_state "filename: '<NAME>.pbstream'"
```

### Using the map

Put the map (`.pbstream` file) into [`navigation/ca_cartographer/pbstream`](https://github.com/RoboticaUtnFrba/create_autonomy/tree/kinetic-devel/navigation/ca_cartographer/pbstream) sharing the name with the [world file](https://github.com/RoboticaUtnFrba/create_autonomy/tree/kinetic-devel/ca_gazebo/worlds).

### Extra notes

If you go and come again to the same start place `cartographer` will be able to define a loop closure.
Enabling `ceres` (scan matching) improves the map quality.

With `slam_gmapping`, after having mapped the environment, you generate a PGM calling a rosservice, in the case of `cartographer` the service generates a _pbstream_. If you want the PGM to use it with, for example, `map_server` + `amcl` you can call:

```bash
cartographer_pbstream_to_ros_map -pbstream_filename <PbstreamFullPath>
```

and it will generate a PGM.
