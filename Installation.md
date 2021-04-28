# Prerequisites
* This package is tested on [Ubuntu 18.04](http://releases.ubuntu.com/18.04.3/), it is assumed you have it installed. 
* These instructions also consider you have [ROS Melodic](http://wiki.ros.org/melodic/Installation/Ubuntu) installed.

# Workspace setup
We recommend using *catkin-tools* for your workspace. Following dependencies have to be installed before configuring the workspace:

`sudo apt-get install python-wstool python-catkin-tools libssh2-1-dev unzip libyaml-cpp0.5v5 libblas-dev liblapack-dev`

Next, initialize workspace using catkin tools:

```
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws
catkin init
catkin config --extend /opt/ros/melodic
catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release
cd ~/catkin_ws
catkin build
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

# Dependencies
Following dependencies have to be installed:

```
sudo apt-get install ros-melodic-octomap-ros ros-melodic-octomap-ros ros-melodic-octomap \ 
ros-melodic-octomap-server ros-melodic-octomap-rviz-plugins ros-melodic-ompl git ros-melodic-moveit \
ros-melodic-moveit-visual-tools ros-melodic-dynamixel-workbench-msgs libompl-dev
```

## Workspace packages
Additionally, you will need to install some packages into your workspace:

```
git clone https://github.com/larics/aerial_manipulators.git

git clone https://github.com/suiauthon/impedance_control

git clone https://github.com/larics/topp_ros.git

git clone https://github.com/larics/larics_gazebo_worlds.git
```