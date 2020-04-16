The following page covers how to run planning and [navigation](http://wiki.ros.org/navigation) algorithms with both the simulator (Gazebo) and the real robot:

- [`move_base`](http://wiki.ros.org/move_base)

***

## move_base

`move_base` runs automatically so you only need to send goals and the robot will try to reach them.

```bash
# Send a goal with move_base
# Specify the pose (x, y, yaw)
roslaunch ca_move_base send_goal.launch x:=0 y:=0 Y:=0
```

### Planners

In order to select planners you have two options:

```bash
export GLOBAL_PLANNER=navfn
export LOCAL_PLANNER=dwa
```