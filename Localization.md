The following page covers how to run localization algorithms with both the simulator (Gazebo) and the real robot:

- [amcl](http://wiki.ros.org/amcl)
- [cartographer](http://wiki.ros.org/cartographer)

***

## amcl

```bash
# TODO
```

***

## cartographer

### Gazebo

```bash
# Run cartographer in pure localization mode
export LOCALIZATION=pure_localization
# Specify the pbstream file associated with the environment
export PBSTREAM=<pbstream_name>
# If you want to see RViz, there is a launch file with a predefined setting
export RVIZ=true
export RVIZ_CONFIG=cartographer
# Run gazebo in any environment (like a House)
roslaunch ca_gazebo create_house.launch
# Execute pure localization node
roslaunch ca_cartographer pure_localization.launch load_state_filename:=<PbstreamFullPath>
```

### Real robot

```bash
# TODO
```

### Extra notes

If you are going to use `cartographer` with pure localization, you don't need a PGM. `cartographer` will load the state of the _pbstream_ and will do the localization based on that.