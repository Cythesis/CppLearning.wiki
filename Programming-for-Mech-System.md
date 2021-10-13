## Fetching new content 
To fetch new content from this subject, input these command in the terminal in your git directory:
```
git fetch origin subject
git merge origin/subject --allow-unrelated-histories
git push
```

## Linux Commands
```cpp
/* Create shortcuts */
ln -s <path>

/* Delete file */
rm <path>
```

## ROS
ROS is an example of Component Based Software Engineering Paradigm (CBSE). CBSE is an approach to software development that relies on software reuse. 
Components are specified by their interfaces. A component in ROS is called a node. A node has inputs and outputs. The build system for ROS is catkin_make. 
### Sleep
ROS Rate allows you to specify the rate at which you want the program to operate at (10Hz).
```cpp
ros::Rate loop_rate(10);
loop_rate.sleep();
```

### ROS Message
To convert ROS specific message to C++ messages you need to obtain the data:
```cpp
std_msgs::Float64 msg = 4;
double value_x = msg.data;
std::court << msg.data << std::endl;
```
### ROS commands
List of ROS commands to be entered from the Linux terminal. Include `-h` to any command in order to display the help menu. Double tab to auto-complete.
* `rostopic list` : list of ros topics. include (-v) verbose mode for more information.
* `rostopic info` :
* `rostopic echo` :
* `rosmsg info` :
* `rostopic pub` :
* `rosrun <package_name> <executable_name>` :
* `rosnode info` :
* `rqt` : Can change level of information published in logger level.

## Trees and graphs
### Tree
A tree stores hierarchical data. It composes of nodes and edges (the link between nodes). A tree has N nodes and N-1 edges. A tree can be called a recursive data structure. Some of the terms used in tree structures are:
* **Root**: the single topmost node
* **Children**: the lower node
* **Parent**: the upper node
* **Sibling**: children's of the same node
* **Leaf**: nodes with no child
* **Ancestor**: All parents of a node
* **Depth**: No. of edges in path from root to x
* **Height**: No. of edges in longest path from x to a leaf
* **Binary Tree**: A tree in which each node can have at most 2 children
* **Generic Tree**: A tree in which each node can have any amount of children

An example of a binary tree node can be created as shown:
```cpp
struct Node {
  int data
  Node* left;
  Node* right;
};
```

Applications of tree structures include:
* Storing naturally hierarchical data
* Organize data for quick search and insertion
* Trie dictionary
* Network routing algorithm
### Graph
A graph has no roots. A graph consists of a set of nodes (vertices) and a set of edges that can connect to any other nodes.  A graph (G) is an ordered pair of a set (V) of vertices and a set of (E) of edges where G=(v,E). 
* Graphs can be directed (digraph) or undirected. An undirected graph has edges that connect both ways while directed have edges in one direction. 
* Graphs can be weighted or unweighted. Weighted graphs has edges associated with cost. 

### Depth First Search
Depth first search uses stack. Depth first search searches a path before moving on to another path.

### Breadth First Search
Breadth first search uses queue. Breadth first search explores all nodes around a node before moving onto another node. Used to explore the shortest path to an destination. Does not include weights.

### A*
A* is a search method that is similar to BFS but uses weighted edges.

### Search Example
[Can be found here](https://github.com/Cythesis/CppLearning/blob/main/examples/BreadthFirstSearch.cpp)

## Data Structures
### Vector
* Similar to an array but more functionalities
* Dynamically allocate memory (but take a relatively long time to do so)
* Can access memory by position

### Stack / Queue / Deque
* Provide LIFO / FIFO Access
* Can access both ends but cannot access middle

### Set
* Ordered sequence based on value.

### Map
* Keys used to access associated values.

## Threads
Threads are the smallest sequence of programmed instructions that can be managed individually by a scheduler. The aim of threading in C++ is to improve performance and perform tasks in parallel. To create a thread:
```cpp
#include <thread>
std::thread t1(<function>,<variables>,<variables>...);
t1.join();
```
By calling `t1.join()`, the main thread will wait for t1 to reach the finish line before ending. Alternatively, you can use `t1.detach()` which detaches from the main process and will act on its own. 
* To see if a process is joinable you can use `t1.joinable()`. 
* To determine how many threads your hardware cna run concurrently `std::thread::hardware_concurrency();`
* To pass a reference to a function the `std::ref()` can be used from the library `<functional>`
* To include a class function you need to pass the class name `&DataProcessing::generateSamples`

## Mutex
Mutex is a way to synchronize the access of the common resource. A mutex uses the library `#include <mutex>` and is passes as a reference `std::mutex &mu>`
The methods to use mutex are:
```cpp
#include <mutex>
std::mutex mtx;

// Method 1
mtx.lock()
/* Common data access */
mtx.unlock()

// Method 2
{
std::lock_guard<mutex> lck(mtx);
/* Shared data access */
}

// Method 3
{
std::unique_lock<mutex> lck(mtx);
/* Shared data access */
}
```
Method 1 is the simplest method and is also not recommended as if the code fails, the data will be locked indefinitely. Method 2 locks the shared data within the scope, it locks in construction and unlocks during destruction. Method 3 locks the shared data within the scope and is able to lock or unlock without destruction. 
* A mutex should not include sleep as you don't want to lock everyone out.

## Condition Variables
Condition variable is the synchronization primitives that enable threads to wait until a particular condition occurs. A condition variable uses the library `#include <condition_variable>` and is passes as a reference `std::condition_variable &cond>`
```cpp
#include <condition_variable>
#include <mutex>
std::condition_variable cond;

void function1() {
  cond.notify_one();
  cond.notify_all();
}

void function2() {
  std::unique_lock<mutex> locker(mtx);
  cond.wait(lck, [](){ return !q.empty();});
  /* Shared data access */
  lck.unlock();
}
```
The condition variable ensures that the thread will wait until `notify_one` or `notify_all` is called. The condition variable also takes in an additional parameter called the predicate which is a lambda function describing the condition for which the wait should continue or not. This ensures the thread is waiting without locking others out.

## Others
### Gaussian distribution
```cpp
#include <iostream>
#include <random>

int main() {
  std::random_device rd{};
  std::mt19937 gen{rd()};
  std::normal_distribution<> d{mean,std_dev};
  std::cout << d(gen) << std::endl;
}
```
### Visualisation Histogram
```cpp
#include <iostream>
#include <iomanip>
#include <string>
#include <map>
#include <random>
#include <cmath>

std::map<int, int> hist{};
for(int n=0; n<10000; ++n) {
    ++hist[std::round(d(gen))];
}
for(auto p : hist) {
    std::cout << std::setw(2)
              << p.first << ' ' << std::string(p.second/200, '*') << '\n';
}
```
### Min value array
```cpp
#include <iostream>
using namespace std;

int main()
{
    int data[8] = {2,4,5,6,1,3,4,5};
    
    int min, index, length = 0;
    length = sizeof(data)/sizeof(*data);
    
    for (int i = 0; i < length; i++) {
        if (data[i] < min) {
            min = data[i];
            index = i;
        }
    }
    
    cout << "Minimum value is: " << min << endl;
    cout << "Minimum index is: " << index << endl;

    return 0;
}
```