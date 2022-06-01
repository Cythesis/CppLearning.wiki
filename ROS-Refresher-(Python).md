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

## RQT Graph
To install RQT, in your terminal:
```
sudo apt-get install ros-<distro>-rqt
sudo apt-get install ros-<distro>-rqt-common-plugins
```
In a new terminal:
```
rosrun rqt_graph rqt_graph
```

## ROS Topic
The rostopic tool allows you to get information about ROS topics.
- `rostopic -h`
- `rostopic echo [topic]`
- `rostopic pub [topic]`
- `rostopic list -h`
- `rostopic list -v`
- `rostopic hz [topic]`

## ROS Messages
Communication on topics happens by sending ROS messages between nodes. For the publisher (turtle_teleop_key) and subscriber (turtlesim_node) to communicate, the publisher and subscriber must send and receive the same type of message. This means that a topic type is defined by the message type published on it. The type of the message sent on a topic can be determined using rostopic type.

## ROS Service
Services are another way that nodes can communicate with each other. Services allow nodes to send a request and receive a response. (One time request/response)

### ROS Service

rosservice can easily attach to ROS's client/service framework with services. rosservice has many commands that can be used on services, as shown below:
```
rosservice list         print information about active services
rosservice call         call the service with the provided args
rosservice type         print service type
rosservice find         find services by service type
rosservice uri          print service ROSRPC uri
```

### ROS Param
rosparam allows you to store and manipulate data on the ROS [Parameter Server](http://wiki.ros.org/Parameter%20Server). The Parameter Server can store integers, floats, boolean, dictionaries, and lists. rosparam uses the YAML markup language for syntax. In simple cases, YAML looks very natural: 1 is an integer, 1.0 is a float, one is a string, true is a boolean, [1, 2, 3] is a list of integers, and {a: b, c: d} is a dictionary. rosparam has many commands that can be used on parameters, as shown below:
```
rosparam set            set parameter
rosparam get            get parameter
rosparam load           load parameters from file
rosparam dump           dump parameters to file
rosparam delete         delete parameter
rosparam list           list parameter names
```

## rosmsg & rossrv

### Files Definition
msgs are just simple text files with a field type and field name per line. The field types you can use are:

- int8, int16, int32, int64 (plus uint*)
- float32, float64
- string
- time, duration
- other msg files
- variable-length array[] and fixed-length array[C]

There is also a special type in ROS: Header, the header contains a timestamp and coordinate frame information that are commonly used in ROS. You will frequently see the first line in a msg file have Header header.

```
Header header
string child_frame_id
geometry_msgs/PoseWithCovariance pose
geometry_msgs/TwistWithCovariance twist
```

srv files are just like msg files, except they contain two parts: a request and a response. The two parts are separated by a '---' line. Here is an example of a srv file:

```
int64 A
int64 B
---
int64 Sum
```

### Message Creation (Rosmsg)
In package.xml, include:
```
<build_depend>message_generation</build_depend>
<exec_depend>message_runtime</exec_depend>
```
In CMakeList, add message_generation to find_package():
```
find_package(catkin REQUIRED COMPONENTS
   ...
   message_generation
)
```
Also make sure you export the message runtime dependency.
```
catkin_package(
  ...
  CATKIN_DEPENDS message_runtime ...
  ...)
```
At add_message_files, include the name of your message file:
```
add_message_files(
  FILES
  Num.msg
)
```
Finally, to ensure generate_messages() function is called, uncomment the following lines:
```
generate_messages(
  DEPENDENCIES
  std_msgs
)
```

## Using Msg (Rosmsg)
After making the message, you can show the msg info (in terminal) by:
```
rosmsg show [package]/[msg]
# Or
rosmsg show [msg]
```

## Message Creation (Rossrv)
In package.xml, include:
```
<build_depend>message_generation</build_depend>
<exec_depend>message_runtime</exec_depend>
```
In CMakeList, add message_generation to find_package():
```
find_package(catkin REQUIRED COMPONENTS
   ...
   message_generation
)
```
At add_message_files, include the name of your message file:
```
add_service_files(
  FILES
  AddTwoInts.srv
)
```

## ROS publisher
Publisher and subscriber files are put into the "scripts" folder.
```
mkdir scripts
cd scripts
```
First step is to import rospy and messages:
```py
import rospy
from std_msgs.msg import String
```
Then, in the main function create a publisher object:
```py
pub = rospy.Publisher('publisher_name', String, queue_size=10)
rospy.init_node('talker',anonymous=True)
rate = rospy.Rate(10) # 10hz
while not rospy.is_shutdown():
     hello_str = "hello world %s" % rospy.get_time()
     rospy.loginfo(hello_str)
     pub.publish(hello_str)
     rate.sleep()

if __name__ == '__main__':
    try:
        talker()
    except rospy.ROSInterruptException:
        pass
```

In the CMakeList.txt, include:
```
catkin_install_python(PROGRAMS scripts/talker.py
  DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
)
```

## Subscriber Node
Example:
```
#!/usr/bin/env python
import rospy
from std_msgs.msg import String

def callback(data):
    rospy.loginfo(rospy.get_caller_id() + "I heard %s", data.data)
    
def listener():

    # In ROS, nodes are uniquely named. If two nodes with the same
    # name are launched, the previous one is kicked off. The
    # anonymous=True flag means that rospy will choose a unique
    # name for our 'listener' node so that multiple listeners can
    # run simultaneously.
    rospy.init_node('listener', anonymous=True)

    rospy.Subscriber("chatter", String, callback)

    # spin() simply keeps python from exiting until this node is stopped
    rospy.spin()

if __name__ == '__main__':
    listener()
```
In CMakeList:
```
catkin_install_python(PROGRAMS scripts/talker.py scripts/listener.py
  DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
)
```


















