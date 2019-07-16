RVMI workspace setup
=======

These are the installation guides for installing the RVMI software for robot control. The software is currently running on Ubuntu 16.04 LTS 64bit and ROS Kinetic and Ubuntu 18.04 LTS 64bit and ROS Melodic.

### Table of contents
1. [Fresh install](#fresh-install)
1. [Setup workspace](#setup-workspace)
1. [[User guides]]

# Fresh install
If you just formatted you computer, you can configure your machine with the following steps or by using the pre-made [script](https://raw.githubusercontent.com/RVMI/rvmi_workspace_setup/master/scripts/fresh_install_kinetic.sh)  (only for kinetic at the moment).

Note, if you want to use SSH to download repositories you need first to:  
[Create a new SSH key](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)  
[Adding an SSH Key to your github account](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)  

Install [ROS](http://wiki.ros.org/).

Install *catkin_tools* (for the handy *catkin build* command instead of *catkin_make*) and wstool (to initialize the workspace with rosinstall):
> sudo apt-get install python-wstool python-catkin-tools

# Setup workspace

The guide below assumes that you have ROS configured as explained above and you want to install the robot level code in */home/user/rvmi_ws*. If you want to install in a different folder, substitute the rvmi_ws with your folder name where appropriate.

Since the packages to sync are several, we manage the workspace with rosinstall files, to ensure easy installation, and simple way update to the latest version. 

Some of the repositories are private in the [RVMI github](github.com/RVMI). To gain access to the repositories, contact Bjarne Grossmann (bjarne@m-tech.aau.dk) or Francesco Rovida (francesco@m-tech.aau.dk).

The following steps are also collected in a [script](https://raw.githubusercontent.com/RVMI/rvmi_workspace_setup/master/scripts/rvmi_workspace_setup.sh).

First, create and download repositories:
> cd ~
> mkdir -p rvmi_ws/src && cd rvmi_ws  
> wstool init src https://raw.githubusercontent.com/RVMI/rvmi_workspace_setup/master/config/arm_motion_base.rosinstall

You can merge the arm_motion_base.rosinstall with different configurations (have a look into config folder for all the options):

* *arm_motion_base.rosinstall*: robot drivers, bh_robot description, low_level_logic, skiros and general skills
* *vision.rosinstall*: realsense camera driver, vision packages and skills
* *skiros_examples.rosinstall*: skiros plus skills examples

You can do this with the RVMI bash command that will be available after catkin has been built (see below).

Install the dependencies:
> rosdep install --from-paths src --ignore-src --rosdistro=kinetic -y

Build the workspace:
> catkin build

Source the workspace (this line should be added also to your bash configuration ~/.bashrc):
> source ~/rvmi_ws/devel/setup.bash

In case _package_ is still missing, try to search for it and install it manually:
> apt-cache search ros-kinetic-_package_  
> sudo apt-get install ros-kinetic-_package_

### Bash commands

You can use a shortcuts for updating from the repositories, building the workspace, etc. These command are only available after you compiled successfully you catkin workspace and sourced the setup.bash. The available commands are:
* rvmi u/update <rosinstall_file> - does git pull on all repositories using the specified rosinstall 
* rvmi l/launch main.launch - launch the main rvmi launch file (rvmi_launch/launch/main.launch)

