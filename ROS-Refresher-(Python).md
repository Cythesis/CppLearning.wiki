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
