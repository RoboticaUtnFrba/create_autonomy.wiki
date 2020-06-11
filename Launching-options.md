| Environment variable | Default value |     Range     |                                                                            Description                                                                            |
|:--------------------:|:-------------:|:-------------:|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|         `DEBUG`        |     `false`     | {`true`, `false`} | Run `gzserver` with debug flags. More info [here](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/kinetic-devel/gazebo_ros/launch/empty_world.launch#L34). |
| `ID` | `1` | [`1` - Inf.) | ID of the robot. This will set the namespace: `createID` → `create1`. This value is taken from the `NUM_ROBOTS` variable in the simulation.
| `GLOBAL_PLANNER` | `navfn` | {`carrot`, `navfn`, `sbpl`} | Available global planners. |
|          `GUI`         |      true     | {`true`, `false`} | Disable Gazebo GUI (`gzclient`).                                                                                                                                  |
| `LASER` |  `rplidar` | {`astra`, `kinect`, `r200`, `rplidar`, `xtion_pro`} | Select laser type for navigation.
| `LOCAL_PLANNER` | `teb` | {`dwa`, `teb`, `trajectory_rollout`} | Available local planners.
|   `LOCALIZATION`       |     `none`    | {`none`, `amcl`, `cartographer`, `octomap`, `pure_localization`, `slam`} | Select the algorithm to perform mapping, localization or SLAM.                                                                                                      |
|      `NUM_ROBOTS`      |       `1`       |   [`0` - Inf.)  | Spawn `NUM_ROBOTS` number of robots to the simulation.                                                                                                            |
|        `PAUSED`        |     `false`     | {`true`, `false`} | Start the simulation paused. More info [here](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/kinetic-devel/gazebo_ros/launch/empty_world.launch#L28).     |
|         `RVIZ`         |      `true`     | {`true`, `false`} | Launch RViz.                                                                                                                                                      
| `RVIZ_CONFIG` | `robot_description` | (roscd ca_tools)/rviz/* | Define the RViz configuration file from the aforementioned directory.
| `STACK` | `turtlebot` | {`roomblock`, `turtlebot`} | Select the stack that the robot will support and have the sensors with.
| `VERBOSE` | `false` | {`true`, `false`} | Increase verbosity of Gazebo logs (show more data).
|       `VISUALIZE`      |     `false`     | {`true`, `false`} | Visualize rays.                                                                                                                                                   |