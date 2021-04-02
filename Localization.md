The following page covers how to run localization algorithms with both the simulator (Gazebo) and the real robot:

- [`amcl`](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Localization#adaptive-montecarlo-localization-amcl)
- [`cartographer`](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Localization#cartographer)
- [`lama`](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Localization#large-maps-framework-lama)
- [`robot_localization`](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Localization#robot_localization)

***

## [Adaptive Montecarlo Localization (AMCL)](http://wiki.ros.org/amcl)

`amcl` needs a map to localize in the environment.

### Gazebo

```bash
# Define amcl as localization algorithm
export LOCALIZATION=amcl
# Open RViz
export RVIZ=true
# Select the sensor
export LASER=rplidar
# Run the simulation in the specified environment
roslaunch ca_gazebo create_sweet_house_5.launch
```

### Real robot

```bash
# TODO
```

***

## [cartographer](http://wiki.ros.org/cartographer)

### Gazebo

```bash
# Run cartographer in pure localization mode
export LOCALIZATION=pure_localization
# If you want to see RViz set this to true
export RVIZ=true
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

## [Large Maps Framework (LaMa)](http://wiki.ros.org/Large%20Maps%20Framework)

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

***

## [robot_localization](http://docs.ros.org/en/melodic/api/robot_localization/html/index.html)

This package uses an Extended Kalman Filter (EKF) to improve the local estimate of the robot pose.

### Gazebo

```bash
# Don't use a global localization algorithm (optional)
export LOCALIZATION=
# Open RViz
export RVIZ=true
# Select any sensor
export LASER=rplidar
# Run the simulation in an empty environment
roslaunch ca_gazebo create_empty_world.launch
# Move the robot with the keyboard
roslaunch ca_tools keyboard_teleop.launch
```

To visualize the data correctly in RViz, set the reference frame to `odom`:

![RViz](https://i.imgur.com/8rcp5wf_d.webp?maxwidth=760&fidelity=grand)

Also, enable the wheel and fused  odometries:

![Odometries](https://i.imgur.com/eNO59nB.png)

You should see something like this:

![Sensor Fusion](https://i.imgur.com/k9HKR02.png)

### Real robot

```bash
# TODO
```