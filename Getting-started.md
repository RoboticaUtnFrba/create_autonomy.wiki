[ROS](http://ros.org) stack for iRobot [Create 2](http://www.irobot.com/About-iRobot/STEM/Create-2.aspx).
It wraps the C++ library [libcreate][libcreate], which uses iRobot's [Open Interface Specification][oi_spec].

* Author: [Jacob Perron](http://jacobperron.ca) ([Autonomy Lab](http://autonomylab.org), [Simon Fraser University](http://www.sfu.ca))
* Maintainer: [Emiliano Borghi](https://www.linkedin.com/in/e-borghiorue) ([Ekumen](https://www.ekumenlabs.com/), [UTN FRBA](https://www.frba.utn.edu.ar/en/))

## Getting started

1. Clone this repo and its dependencies

    ``` bash
    cd ~/create_ws
    git clone https://github.com/RoboticaUtnFrba/create_autonomy.git
    git clone https://github.com/RoboticaUtnFrba/libcreate.git
    sudo apt-get install -y python3-vcstool
    vcs import . < create_autonomy/dependencies.repos
    ```

2. Setup USB permissions in the host

    ```bash
    source ~/create_ws/src/create_autonomy/ca_bringup/scripts/udev/create_rules.sh
    ```

3. [Setup Docker](https://github.com/RoboticaUtnFrba/create_autonomy/wiki/Setup-Docker)

4. Build workspace

    ``` bash
    cd ~/create_ws
    catkin_make
    ```

5. Have fun!

## Contributions

Contributing to the development and maintenance of _create\_autonomy_ is encouraged. Feel free to open issues or create pull requests on [GitHub](https://github.com/RoboticaUtnFrba/create_autonomy/issues).

![iRobot Create 2](https://i.imgur.com/r4Dx3j9.jpg)

[libcreate]:  https://github.com/RoboticaUtnFrba/libcreate
[oi_spec]:  https://www.adafruit.com/datasheets/create_2_Open_Interface_Spec.pdf