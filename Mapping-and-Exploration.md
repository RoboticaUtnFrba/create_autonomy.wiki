The following page covers how to run mapping algorithms with both the simulator (Gazebo) and the real robot:

- [`hector_slam`](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Mapping-and-Exploration#hector_slam)
- [`octomap`](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Mapping-and-Exploration#octomap)
- [`rtabmap_ros`](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Mapping-and-Exploration#rtab-map)
- [`slam_gmapping`](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Mapping-and-Exploration#slam_gmapping)

Exploration packages:

- [`explore_lite`](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Mapping-and-Exploration#exploration)

***

## [hector_slam](http://wiki.ros.org/hector_slam)

### hector_slam + map_server

#### Gazebo

```bash
export LOCALIZATION=hector_mapping
export RVIZ=true
export LASER=rplidar
roslaunch ca_gazebo create_house.launch
```
On another console, move the robot around:

```bash
roslaunch ca_tools keyboard_teleop.launch
```

Map the environment and when finished, save the map:

```bash
rosrun map_server map_saver -f <NAME_OF_THE_ENVIRONMENT>
```

#### Real robot

```bash
# TODO
```

### hector_slam + geotiff

#### Gazebo

```bash
export LOCALIZATION=hector_geotiff
export RVIZ=true
export LASER=rplidar
roslaunch ca_gazebo create_house.launch
```
On another console, move the robot around:

```bash
roslaunch ca_tools keyboard_teleop.launch
```

Map the environment and when finished, save the map:

```bash
roslaunch ca_hector geotiff_map_saver.launch
```

This will store it under `ca_hector/maps` with the name `_ts.tif` and `_ts.tfw`, where is the name of the mapped environment.

#### Real robot

```bash
# TODO
```

***

## [octomap](https://github.com/OctoMap/octomap_mapping)

Octomap is a 3D mapping technique using Octrees:

> Hornung, A., Wurm, K.M., Bennewitz, M. et al. OctoMap: an efficient probabilistic 3D mapping framework based on octrees. Auton Robot 34, 189–206 (2013). https://doi.org/10.1007/s10514-012-9321-0

### Gazebo

```bash
# Select a local planner (optional)
export LOCAL_PLANNER=trajectory_rollout
# Open RViz
export RVIZ=true 
# Octomap mapping is enabled with "octomap" keyword
export LOCALIZATION=octomap
# A 3D camera MUST be selected
export LASER=d435
# Launch an environment in Gazebo
roslaunch ca_gazebo create_sweet_house_5.launch
```

### Real robot

```bash
# TODO
```

***

## [RTAB-Map](http://wiki.ros.org/rtabmap_ros)

### Gazebo

```bash
# Select method
export LOCALIZATION=rtab
# Select a 3D camera
export LASER=d435
# Open RViz
export RVIZ=true
# Open simulator with RViz
roslaunch ca_gazebo create_sweet_house_5.launch
```

### Real robot

```bash
# Select method
export LOCALIZATION=rtab
# Select a 3D camera
export LASER=d435
# Open RViz
export RVIZ=true
# Bring up robot with RViz
roslaunch ca_bringup complete.launch
```

***

## [slam_gmapping](http://wiki.ros.org/slam_gmapping)

In order to create a map, you'll need to setup `slam_gmapping` in the robot. The description for that is described [here](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Simultaneous-Localization-and-Mapping-(SLAM)#slam_gmapping).

For controlling the robot during the mapping process is recommended to move the robot with any of these methods:

```bash
# Use the keyboard
roslaunch ca_tools keyboard_teleop.launch
# Use the joystick
roslaunch ca_tools joy_teleop.launch
```

After creating a map, you can generate the PGM and YAML files with `map_server`:

```bash
rosrun map_server map_saver -f my_map
```

***

# [Exploration](http://wiki.ros.org/explore_lite)

To automatically build a map, you can send the robot to explore the environment. This can be done with `explore_lite` which is a greedy frontier-based exploration package.

Launch the robot in a cave with a mapping/SLAM algorithm:

```bash
export LOCALIZATION=hector_mapping
export RVIZ=true
export LASER=rplidar
roslaunch ca_gazebo create_cave.launch
```

Then, run the exploration node:

```bash
roslaunch ca_mapping_exploration explore_lite.launch
```

**Note**: Cartographer doesn't work with exploration because how it represents the map.