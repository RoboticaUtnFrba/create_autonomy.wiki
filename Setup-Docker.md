# Setup Docker image for local development

### Index

1. [Install Docker](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Setup-Docker#step-1-install-docker)
2. [Install `nvidia-container-toolkit`](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Setup-Docker#step-2-install-nvidia-container-toolkit)
3. [Create the container](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Setup-Docker#step-3-build-the-image)
4. [Start the container](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Setup-Docker#step-4-start-the-container)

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

## Step 2: Install `nvidia-container-toolkit`

In order to use the GPU within Docker, you need to install `nvidia-container-toolkit`.

```bash
sudo apt-get install -y nvidia-container-toolkit
```

**Notes:** 

- For Ubuntu 20.04, this step might not work. If so, check [this link](https://www.server-world.info/en/note?os=Ubuntu_20.04&p=nvidia&f=2).

- **Reboot the machine** after moving onto the next step.

## Step 3: Build the image

The development image needs to be built the first time, and it will install all the dependencies that the robot will require.

Go to the root of this repository and execute:

```bash
cd /path/to/create_autonomy

./docker/build
```

The build script will automatically detect whether you have an NVIDIA GPU or not. 

## Step 4: Start the container

To execute the container, you can use the run script:

```bash
./docker/run
```

----

More information can be found in [this Jupyter Notebook](https://github.com/RoboticaUtnFrba/ros-workshop/blob/master/notebooks/01_docker.ipynb).