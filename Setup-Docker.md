# ROS Melodic + Gazebo 9 on Docker

### Index

1. Install Docker
2. Install `nvidia-container-toolkit`
3. Create the container
4. Start the container

## Step 1: Install Docker
[Install docker](https://docs.docker.com/engine/installation/linux/ubuntu/) and [configure after postintalling it](https://docs.docker.com/install/linux/linux-postinstall/).

To run docker without superuser:

```bash
sudo groupadd docker
        
sudo gpasswd -a ${USER} docker
        
sudo service docker restart
```

**Reboot the machine** after doing these steps.

## Step 2: Install `nvidia-container-toolkit`

```bash
sudo apt-get install -y nvidia-container-toolkit
```

## Step 3: Creating the container

This repository contains the Dockerfile. Move into the directory containing the file and type

The command below will **create** the container from the base image if it doesn't exist and log you in.

```bash
./docker/build
```

The build script will automatically detect whether you are running with an Nvidia setup or not. 

## Step 4: Start the container

To run the container, you can use the run script:

```bash
./docker/run
```

# References

* http://wiki.ros.org/docker/Tutorials/Docker
* http://wiki.ros.org/docker/Tutorials/Hardware%20Acceleration
* http://wiki.ros.org/docker/Tutorials/GUI