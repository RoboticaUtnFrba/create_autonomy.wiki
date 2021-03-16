# Setup Docker image for local development

### Index

1. [Install Docker](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Setup-Docker#step-1-install-docker)
2. [Install `nvidia-container-toolkit`](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Setup-Docker#step-2-install-nvidia-container-toolkit)
3. [Create the container](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Setup-Docker#step-3)
4. [Start the container](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Setup-Docker#step-4)
5. [References](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Setup-Docker#references)

## Step 1: Install Docker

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