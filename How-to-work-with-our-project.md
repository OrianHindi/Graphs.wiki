Hello user,

at this page we will explain you all the interfaces, classes and functions.

The graph is constructed from five packages:

algorithms, data structur, GUI, test and utils.

lets show you the three main packages:

**data structure:**

**graph-** this interface represents a graph with few functions.

getters and setters, add node, connect, remove node and remove edge.

**DGraph-** this class implements graph interface, and realize all the functions.

in addition, DGraph implements Serializable.

**edge_data-** this interface represents edge in the graph.

edge is a line between two points.

edge_data includes getters and setters of all the properties of the edge.

the properties:

Src- the point from which the edge get out

Dest- the point from which the edge get in

Weight- the "Weight" of the edge, is the "cost" to over on the edge.

Tag- boolean factor to know if we was at that edge.

**Edge-** this class implements edge_data interface, and realize all the functions.

the class include constructors.

**node_data-** this interface represents node in the graph. (point)

node is a point in a graph. the nodes connected with edges.

node_data includes getters and setters of all the properties of the node.

the properties:

Key- the number of the point. like ID.

Location- the location at (x,y,z) 3D.

Weight- " how much i pay to get this point ? "

Tag- boolean factor to know if we was at that node.

**Node-** this class implements node_data interface, and realize all the functions.

the class include constructors.

**algorithms:**

**graph_algorithms-** this interface represents the algorithms are work on the graphs.

with those algorithms we can to provide information about the graph.

the properties of the interface:

init- initialize graph.

copy- deep copy of the graph.

isConnected- we check if the graph is strong connected.

shortestPathDist-

shortestPath-

TSP- 

**Graph_Algo-** this class implements graph_algorithm and realize all the functions.

in addition, we provide options to init and save the graph from file.

We make some auxiliary functions to make it better and readable, like STPRec, transPose and DFSUtil.

**GUI:**




















**Class Dgraph:**

In class Dgraph we did functions such as:

remove node, remove edge,

connect – that connects between two nodes,

edgeSize – returns the number of edges and more functions.



***

**Class Graph_Algo:**

In class Graph_Algo we did functions such as: isConnected that returns true or false whether the graph is connected. graph is connected when it has at least one vertex and there is a path between every pair of vertices. Another function is shortestPathDist that returns the length of the shortest path between src and dest.

***

**Class Graph_GUI:**

This class allowed to display a graph, save it, run algorithms on it, and display his results. In Graph_GUI we did functions like: print graph, add edge, add node and more.

***
