The following page covers how to run localization algorithms with both the simulator (Gazebo) and the real robot:

- [`amcl`](http://wiki.ros.org/amcl) + [`map_server`](http://wiki.ros.org/map_server)
- [`cartographer`](http://wiki.ros.org/cartographer)
- [`lama`](http://wiki.ros.org/Large%20Maps%20Framework)

***

## amcl + map_server

`amcl` needs a map to localize in the environment.

### Gazebo

```bash
# Define amcl as localization algorithm
export LOCALIZATION=amcl
# Open RViz with its corresponding config file
export RVIZ_CONFIG=localization
# Select the sensor
export LASER=rplidar
# Run the simulation in the specified environment
roslaunch ca_gazebo create_house.launch
```

### Real robot

```bash
# TODO
```

***

## cartographer

### Gazebo

```bash
# Run cartographer in pure localization mode
export LOCALIZATION=pure_localization
# If you want to see RViz, there is a launch file with a predefined setting
export RVIZ_CONFIG=cartographer
# Run gazebo in any environment (like a House)
roslaunch ca_gazebo create_house.launch
# Move around the robot using keyboard teleop
roslaunch ca_tools keyboard_teleop.launch
```

### Real robot

```bash
# TODO
```

### Extra notes

If you are going to use `cartographer` with pure localization, you don't need a PGM. `cartographer` will load the state of the _pbstream_ and will do the localization based on that.

***

## lama

### Gazebo

```bash
export LOCALIZATION=lama
export RVIZ=true
export LASER=rplidar
roslaunch ca_gazebo create_house.launch
```

### Real robot

```bash
# TODO
```