## Table of contents

1. Connect to the robot
    1. Use VNC
        1. Provide a public hostname
        2. Power up
        3. Connecting to the robot
        4. Launching the robot stack
    2. Use SSH
    3. [Connect to the ROS master](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Remote-connection#connect-to-the-ros-master)

---

## Use VNC

### [One-time only] Provide a public hostname

1. Install x11vnc: `sudo apt install -y x11vnc`
2. Create a [NoIP](http://no-ip.com/) hostname with an **IPv6 IP**
3. Setup [DUC](https://www.noip.com/support/knowledgebase/installing-the-linux-dynamic-update-client-on-ubuntu/) in Nvidia Jetson Nano to automatically assign the IP

### Power up

Make sure the robot is turned on and connected to WiFi.

### Connecting to the robot

Establish an SSH tunnel from the robot to the local computer. **This process will request a password.**

```bash
sudo ssh create1@create1-nvidia.ddns.net -L 5900:localhost:5900 "x11vnc -display :0 -noxdamage -auth guess -usepw"
```

Access to the screen through the port `5900`. Open [Remmina](https://remmina.org/) and select the option **VNC**, then use this address:

```bash
localhost:5900
```

### Launching the robot stack

```bash
# Configure the following settings
export LASER=rplidar 
export LOCALIZATION=pure_localization 
export LOCAL_PLANNER=teb 
export GLOBAL_PLANNER=navfn 

roslaunch ca_bringup complete.launch
```

More settings can be found [here](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Launching-options).

***

## Connect to the ROS master

Before launching any node you have to _configure the ROS master_ in the robot.

```bash
roscd ca_bringup/scripts

source robot_network_config.sh
```

This command will return the IP of the robot that **you will need later**.

In the host, run this:

```sh
$ roscd ca_bringup/scripts

$ source remote_access_config.sh <ROBOT_IP>
```

Whenever you open a new terminal, you'll have to configure the network variables again.
