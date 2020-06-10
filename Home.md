RVMI workspace setup
=======

These are the installation guides for installing the RVMI software for robot control. The software is currently running on Ubuntu 16.04 LTS 64bit and ROS Kinetic and Ubuntu 18.04 LTS 64bit and ROS Melodic.

### Table of contents
1. [Fresh install](#fresh-install)
1. [Setup workspace](#setup-workspace)
1. [[User guides]]

# Fresh ROS install
If you want to use SSH to download repositories you need first to:  
[Create a new SSH key](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)  
[Adding an SSH Key to your github account](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)  

If you just formatted you computer, you can configure your machine by using the pre-made [script](https://raw.githubusercontent.com/RVMI/rvmi_workspace_setup/master/scripts/fresh_install.sh) , which selects automatically the right distro for you or install ROS manually by following the instructions [here](http://wiki.ros.org/).

After the installation, source ROS (this line should be added also to your bash configuration ~/.bashrc):
> source /opt/ros/<ROS_DISTRO>/setup.bash

Here <ROS_DISTRO> must be replaced with the installed one (e.g. melodic).

# Setup workspace

The guide below assumes that you have ROS configured as explained above and you want to install the robot level code in */home/user/rvmi_ws*. If you want to install in a different folder, substitute the rvmi_ws with your folder name where appropriate.

Since the packages to sync are several, we manage the workspace with rosinstall files, to ensure easy installation, and simple way update to the latest version. 

Some of the repositories are private in the [RVMI github](github.com/RVMI). To gain access to the repositories, contact Bjarne Grossmann (bjarne@m-tech.aau.dk) or Francesco Rovida (francesco@m-tech.aau.dk).

First, create and download repositories:
> cd ~  
> mkdir -p rvmi_ws/src && cd rvmi_ws  
> wstool init src https://raw.githubusercontent.com/RVMI/rvmi_workspace_setup/master/config/arm_motion_base.rosinstall

You can merge the arm_motion_base.rosinstall with different configurations (have a look into config folder for all the options):

* *arm_motion_base.rosinstall*: robot drivers, bh_robot description, low_level_logic, skiros and general skills
* *vision.rosinstall*: realsense camera driver, vision packages and skills
* *skiros_examples.rosinstall*: skiros plus skills examples

You can do this with the RVMI bash command that will be available after catkin has been built (see below). 

# Install dependencies

First, install the standard ROS dependencies and build the workspace:
> rosdep install --from-paths src --ignore-src --rosdistro=$ROS_DISTRO -y  
> catkin build

Source the workspace (this line should be added also to your bash configuration ~/.bashrc):
> source ~/rvmi_ws/devel/setup.bash

and install additional dependencies:

> rosrun rvmi_workspace_setup install_dependencies.sh

In case _package_ is still missing, try to search for it and install it manually:
> apt-cache search ros-kinetic-_package_  
> sudo apt-get install ros-kinetic-_package_

### Running with python3

If you need to run with python3 while sourcing the devel space, you can use a virtual environment to make sure that the correct python version is used:
```sh
sudo apt-get install python3-venv
python3 -m venv ~/env --system-site-packages 
source ~/env/bin/activate
```

The line `source ~/env/bin/activate` can be added to your ~/.bashrc so it will automatically be done when opening a new terminal. 
### Bash commands

You can use a shortcuts for updating from the repositories, building the workspace, etc. These command are only available after you compiled successfully you catkin workspace and sourced the setup.bash. The available commands are:
* rvmi u/update <rosinstall_file> - does git pull on all repositories using the specified rosinstall 
* rvmi l/launch <launch_file> - roslaunch from rvmi_launch/launch folder 
* rvmi L/LAUNCH <launch_file> - launch from rvmi_launch/launch folder using [rosmon](https://github.com/xqms/rosmon) 

### Example of robot simulation launch
Type the following commands in 3 different terminals:
* rvmi l core.launch
* rvmi L robot.launch
* rvmi L simulation.launch
