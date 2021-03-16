# Setup Docker image for local development

This guide explains how to setup Docker for local development NOT intended to be used in a robot.

### Index

0. [Prerequisites](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Setup-Docker#step-0-prerequisites)

    a. [Create workspace](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Setup-Docker#step-a-create-workspace)

    b. [Install Docker](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Setup-Docker#step-b-install-docker)

    c. [Install `nvidia-container-toolkit`](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Setup-Docker#step-c-install-nvidia-container-toolkit)

1. [Build the image](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Setup-Docker#step-1-build-the-image)
2. [Start the container](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Setup-Docker#step-2-start-the-container)

## Step 0: Prerequisites

### Step a: Create workspace

- Create the following directory structure in your machine

```bash
mkdir -p ~/create_ws/src
```

- Clone this repo inside

```bash
cd ~/create_ws/src

git clone git@github.com:RoboticaUtnFrba/create_autonomy.git
```

This process will require you to setup your SSH keys. More information can be found in [this Jupyter Notebook](https://github.com/RoboticaUtnFrba/ros-workshop/blob/master/notebooks/01_docker.ipynb).

### Step b: Install Docker

Install docker and configure after post-installing it:

```bash
sudo apt-get update

sudo apt-get install -y apt-transport-https ca-certificates curl gnupg-agent software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

sudo apt-get update

sudo apt-get install docker-ce docker-ce-cli containerd.io
```

To run docker without superuser:

```bash
sudo groupadd docker
        
sudo gpasswd -a ${USER} docker
        
sudo service docker restart
```

### Step c: Install `nvidia-container-toolkit`

In order to use the GPU within Docker, you need to install `nvidia-container-toolkit`.

```bash
sudo apt-get install -y nvidia-container-toolkit
```

**Notes:** 

- For Ubuntu 20.04, this step might not work. If so, check [this link](https://www.server-world.info/en/note?os=Ubuntu_20.04&p=nvidia&f=2).

- **Reboot the machine** after moving onto the next step.

## Step 1: Build the image

The development image needs to be built the first time, and it will install all the dependencies that the robot will require.

Go to the root of this repository and execute:

```bash
cd cd ~/create_ws/src/create_autonomy

./docker/build
```

The build script will automatically detect whether you have an NVIDIA GPU or not. 

## Step 2: Start the container

To execute the container, you can use the run script:

```bash
./docker/run
```