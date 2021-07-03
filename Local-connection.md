This page explain how to connect to the real robot with a laptop (not an Nvidia Jetson Nano).

This examples uses two USB devices:

- An RPLidar A2, and
- the iRobot Create 2 

## Table of contents

1. [Configure Udev rules](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Local-connection#configure-udev-rules)

    a. [Create rules for iRobot Create 2](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Local-connection#create-rules-for-irobot-create-2)

    b. [Create rules for RPLidar A2](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Local-connection#create-rules-for-rplidar-a2)

    c. [Check rules](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Local-connection#check-rules)

2. [Open Docker image](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Local-connection#open-docker-image)
3. [Run example](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Local-connection#run-example)

---

# Configure [Udev rules](https://opensource.com/article/18/11/udev)

You need to setup Udev rules so the Docker image can find the devices.

The `.rules` files are stored in `ca_bringup/scripts/rules`.

## Create rules for iRobot Create 2

```bash
sudo cp roomba.rules /etc/udev/rules.d
```

## Create rules for RPLidar A2

```bash
sudo cp rplidar.rules /etc/udev/rules.d
```

## Check rules

```bash
sudo service udev reload
sudo service udev restart
```

After these steps, plug in the devices and check if you see `/dev/roomba` and `/dev/rplidar` as volumes in your PC.

If not, Docker won't be able to find them.

# Open Docker image

To properly setup Docker in your computer, follow [this guide](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Setup-Docker).

# Run example

This example creates a map from an unknown environment with [SLAM Gmapping](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Simultaneous-Localization-and-Mapping-(SLAM)#slam_gmapping).
Uses the RPLidar A2 as sensing device and not the IMU because the PC doesn't support I2C devices.

```bash
export RVIZ=true
export IMU=false
export LASER=rplidar
export LOCALIZATION=slam

roslaunch ca_bringup complete.launch
```