### **Welcome to the MyGame wiki!**

![image 1](https://user-images.githubusercontent.com/44636937/72686318-021f5980-3afc-11ea-98a6-7f379aff32cf.png)


### what is a directed graph?
In mathematics, and more specifically in graph theory, a directed graph (or digraph) is a graph that is made up of a set of vertices connected by edges, where the edges have a direction associated with them.

In formal terms, a directed graph is an ordered pair G = (V, A) where[1]

* V is a set whose elements are called vertices, nodes, or points;
* A is a set of ordered pairs of vertices, called arrows, directed edges (sometimes simply edges with the corresponding set named E instead of A), directed arcs, or directed lines. It differs from an ordinary or undirected graph, in that the latter is defined in terms of unordered pairs of vertices, which are usually called edges, arcs, or lines.
The aforementioned definition does not allow a directed graph to have multiple arrows with the same source and target nodes, but some authors consider a broader definition that allows directed graphs to have such multiple arrows (namely, they allow the arrows set to be a multiset). More specifically, these entities are addressed as directed multigraphs (or multidigraphs). On the other hand, the aforementioned definition allows a directed graph to have loops (that is, arrows that connect nodes with themselves), but some authors consider a narrower definition that doesn't allow directed graphs to have loops.[2] More specifically, directed graphs without loops are addressed as simple directed graphs, while directed graphs with loops are addressed as loop-digraphs (see section Types of directed graphs).

### Weighted graph definition
A weighted graph with ten vertices and twelve edges. A weighted graph or a network[9][10] is a graph in which a number (the weight) is assigned to each edge.[11] Such weights might represent for example costs, lengths or capacities, depending on the problem at hand. Such graphs arise in many contexts, for example in shortest path problems such as the traveling salesman problem.

### The Game 
This game has between 0 and 23 levels that each level is harder and harder, meaning more robots playing at once, bigger graph, and many more fruits to catch. There are two options to play the game one is a manual and one is automatic. The different between these two options are:
* manual - when the player controls the robot by clicking the next node that the player wants the robot to go.
* automatic - when the robot runs automatically using our algorithms of finding the shortest path to the fruits. 

in the following pages you can read about each of the classes implementation:

* nodeData
* nodeEdge
* DGraph
* GraphAlgo
* MyGameGUI
* gameLogic 
* Robot
* Fuits
* SimpleGameClient
* KML_Logger

