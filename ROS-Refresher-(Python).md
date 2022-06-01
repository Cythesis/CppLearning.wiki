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

## CMakeList.txt
Your CMakeLists.txt file MUST follow this format otherwise your packages will not build correctly. The order in the configuration DOES count.
- **Required CMake Version** (cmake_minimum_required)
- **Package Name** (project())
- **Find other CMake/Catkin packages needed for build** (find_package())
- **Enable Python module support** (catkin_python_setup())
- **Message/Service/Action Generators** (add_message_files(), add_service_files(), add_action_files())
- **Invoke message/service/action generation** (generate_messages())
- **Specify package build info export** (catkin_package())
- **Libraries/Executables to build** (add_library()/add_executable()/target_link_libraries())
- **Tests to build** (catkin_add_gtest())
- **Install rules** (install())

## ROS Graph Concept
[Nodes](http://wiki.ros.org/Nodes): A node is an executable that uses ROS to communicate with other nodes.

[Messages](http://wiki.ros.org/Messages): ROS data type used when subscribing or publishing to a topic.

[Topics](http://wiki.ros.org/Topics): Nodes can publish messages to a topic as well as subscribe to a topic to receive messages.

[Master](http://wiki.ros.org/Master): Name service for ROS (i.e. helps nodes find each other)

[rosout](http://wiki.ros.org/rosout): ROS equivalent of stdout/stderr

[roscore](http://wiki.ros.org/roscore): Master + rosout + parameter server (parameter server will be introduced later)

## ROS Node
A node really isn't much more than **an executable file** within a ROS package. ROS nodes use a ROS client library to communicate with other nodes. Nodes can **publish or subscribe** to a Topic. Nodes can also **provide or use** a Service.

### ROS Client Library
ROS client libraries allow nodes written in different programming languages to communicate:

rospy = python client library
roscpp = c++ client library

## Useful ROS Commands
- `roscore`
- `rosnode list`
- `rosnode info /rosout`
- `rosrun [package_name] [node_name]`
- `rosnode ping my_turtle`








