## Fetching new content 
To fetch new content from this subject, input these command in the terminal in your git directory:
```
git fetch origin subject
git merge origin/subject --allow-unrelated-histories
git push
```

## Linux Commands
```linux
/* Create shortcuts */
ln -s <path>
```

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
Breadth first search uses queue. Breadth first search explores all nodes around a node before moving onto another node.

### Search Example
```cpp
#include <iostream>
#include <vector>
#include <stack>
#include <set>
#include <queue>
#include <map>
#include <algorithm>

using namespace std;

typedef vector<vector<int> > AdjacencyList;

//Printing the stack
void printStack(stack<int> s)
{
    // If stack is empty then return
    if (s.empty())
        return;


    int x = s.top();

    // Pop the top element of the stack
    s.pop();

    // Recursively call the function PrintStack
    printStack(s);

    // Print the stack element starting
    // from the bottom
    cout << x << " ";

    // Push the same element onto the stack
    // to preserve the order
    s.push(x);
}


vector<int> reconstruct_path(map<int,int> parents, int goal) {
    vector<int> path;
    path.push_back(goal);
    while (parents.find(path.back()) != parents.end()) {
        path.push_back(parents.at(path.back()) );
    }
    std::reverse(path.begin(), path.end());
    return path;
}

void print_path(vector<int> path) {
    for (vector<int>::iterator n = path.begin();
         n != path.end(); n++) {
        cout << *n << " ";
    }
    cout << endl;
}


vector<int> breadth_first_search(AdjacencyList& graph, int start, int goal) {
    cout << "Breadth first search exploration order: ";
    // Additional search variables
    int current;
    map<int,int> parents;
    // create empty set S
    set<int> visited;
    // create empty queue Q
    queue<int> q;
    // add root to S
    visited.insert(start);
    // Q.enqueue(root)
    q.push(start);
    // while Q is not empty:
    while (!q.empty()) {
        // current = Q.dequeue()
        current = q.front();
        q.pop();
        // Printing exploration order
        cout << current << " ";
        // if current is the goal:
        if (current == goal) {
            // return current
            cout << endl;
            return reconstruct_path(parents, current);
        }
        // for each node n that is adjacent to current:
        for (vector<int>::iterator n = graph.at(current).begin();
             n != graph.at(current).end(); n++) {
            // if n is not in S:
            if (visited.find(*n) == visited.end()) {
                // add n to S
                visited.insert(*n);
                // n.parent = current
                parents[*n] = current;
                // Q.enqueue(n)
                q.push(*n);
            }
        }
    }
    vector<int> empty_path={};
    return empty_path;
}

vector<int> depth_first_search(AdjacencyList& graph, int root, int goal) {
    cout << "Depth first search exploration order: ";
    // Additional search variables
    int current;
    map<int,int> parents;
    // create empty set S

    set<int> visted;
    // create empty queue Q
    stack<int> q;
    // add root to S
    visted.insert(root);
    // Q.enqueue(root)
    q.push(root);
    // while Q is not empty:
    while (!q.empty()) {
        // current = Q.dequeue()
        current = q.top();
        // Printing exploration order
        cout << current << " ";
        // if current is the goal:
        if (current == goal) {
            // return current
            cout << endl;
            return reconstruct_path(parents, current);
        }
        // for each node n that is adjacent to current:
        bool unvisited=true;
        for (vector<int>::iterator n = graph.at(current).begin();
             n != graph.at(current).end(); n++) {
            // if n visted not in S:
            if (visted.find(*n) == visted.end()) {
                // add n to S
                visted.insert(*n);
                // n.parent = current
                parents[*n] = current;
                // Q.enqueue(n)
                q.push(*n);//We add node to stack
                unvisited = false;// If we can visit it means we do not pop from stack
                break;//Once we add a node we break here
            }
        }
        if (unvisited){//If we have not visited any node we pop it from stack
            q.pop();
        }
    }
    vector<int> empty_path={};
    return empty_path;
}


int main () {
    // Build the graph
    AdjacencyList house_graph = {
        {1, 2},     // Node 0 is connected to nodes 1 and 2 (via edges)
        {0, 4},     // Node 1 is connected to nodes 0 and 4 (via edges)
        {0, 3, 4},  // Node 2 is connected to nodes 0, 3 and 4 (via edges)
        {2,4,5},
        {1,2,3},
        {3,6},
        {5}
    };

    vector<int> path;

    path = breadth_first_search(house_graph, 5, 1);
    cout << "Path found by breadth first search: ";
    print_path(path);

    path = depth_first_search(house_graph, 5, 1);
    cout << "Path found by depth first search: ";
    print_path(path);

    return 0;
}
```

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