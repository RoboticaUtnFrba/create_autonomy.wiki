Reference link: [installing ROS Melodic on Ubuntu](http://wiki.ros.org/melodic/Installation/Ubuntu).

```bash
$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

$ sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
```

If you experience issues connecting to the keyserver, you can try substituting hkp://pgp.mit.edu:80 or hkp://keyserver.ubuntu.com:80 in the previous command.

```bash
$ sudo apt-get update

$ sudo apt install ros-melodic-desktop-full

$ sudo rosdep init

$ rosdep update

$ echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc

$ source ~/.bashrc

$ sudo apt-get install -y python-rosinstall python-rosinstall-generator python-wstool build-essential python3-vcstool
```

Check if everything worked fine:

```bash
$ echo $ROS_DISTRO
> melodic
```