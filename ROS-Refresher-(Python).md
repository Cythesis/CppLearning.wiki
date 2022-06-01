## Creating a catkin workspace
To create a workspace with name "catkin_ws", copy the following into your terminal:
```
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/
catkin_make
```

## Changing ROS workspace folder
To change workspace folder, add the path to bashrc and delete the previous one. Only the workspace at the end is chosen as the workspace.

In your terminal:
```
sudo gedit ~/.bashrc
```
In the bashrc source your workspace:
```
source ~/catkin_ws/devel/setup.bash
```
NOTE: You need to open a new terminal for the changes to take effect.

## Creating a ROS Package
In your terminal:
```
cd ~/catkin_ws/src
catkin_create_pkg beginner_tutorials std_msgs rospy roscpp
```
```
# This is an example, do not try to run this
# catkin_create_pkg <package_name> [depend1] [depend2] [depend3]
```

## Package.xml
Package.xml is a file that contains the project's:
- Description
- Maintainer / Author
- License / Version
- URL
- Dependencies

### Description
First update the description tag:
```
<description>The beginner_tutorials package</description>
```
Change the description to anything you like, but by convention the first sentence should be short while covering the scope of the package. If it is hard to describe the package in a single sentence then it might need to be broken up.

### Dependencies
Main tags are: <build_depend> and <exec_depend> which specify package needed to build and run respectively. Packages have to be added for build and run separately so remember to include build and exec dependencies:
```
<build_depend>roscpp</build_depend>
<build_depend>rospy</build_depend>
<build_depend>std_msgs</build_depend>

<exec_depend>roscpp</exec_depend>
<exec_depend>rospy</exec_depend>
<exec_depend>std_msgs</exec_depend>
```






