In mathematics, and more specifically in graph theory, a directed graph (or digraph) is a graph that is made up of a set of vertices connected by edges, where the edges have a direction associated with them.

In formal terms, a directed graph is an ordered pair G = (V, A) where[1]

V is a set whose elements are called vertices, nodes, or points;
A is a set of ordered pairs of vertices, called arrows, directed edges (sometimes simply edges with the corresponding set named E instead of A), directed arcs, or directed lines.
It differs from an ordinary or undirected graph, in that the latter is defined in terms of unordered pairs of vertices, which are usually called edges, arcs, or lines.

The aforementioned definition does not allow a directed graph to have multiple arrows with the same source and target nodes, but some authors consider a broader definition that allows directed graphs to have such multiple arrows (namely, they allow the arrows set to be a multiset). More specifically, these entities are addressed as directed multigraphs (or multidigraphs).
On the other hand, the aforementioned definition allows a directed graph to have loops (that is, arrows that connect nodes with themselves), but some authors consider a narrower definition that doesn't allow directed graphs to have loops.[2] More specifically, directed graphs without loops are addressed as simple directed graphs, while directed graphs with loops are addressed as loop-digraphs (see section Types of directed graphs).
## About
This interface represents a directional weighted graph.
The interface has a road-system or communication network in mind - and should support a large number of nodes (over 100,000). The implementation should be based on an efficient compact representation (should NOT be based on a n*n matrix).
## methods implementation
### public node_data getNode(int key)
      return the node_data by the node_id,
      @param key - the node_id
      @return the node_data by the node_id, null if none.
### public edge_data getEdge(int src, int dest)
      return the data of the edge (src,dest), null if none.
### public void addNode(node_data n)
      add a new node to the graph with the given node_data.
### public void connect(int src, int dest, double w)
      Connect an edge with weight w between node src to node dest.
### public Collection<node_data> getV()
      This method returns a pointer (shallow copy) for the
      collection representing all the nodes in the graph.
### public Collection<edge_data> getE(int node_id)
      This method return a pointer (shallow copy) for the
      collection representing all the edges getting out of
      the given node (all the edges starting (source) at the given node).
### public node_data removeNode(int key)
       Delete the node (with the given ID) from the graph -
       and removes all edges which starts or ends at this node.
### public edge_data removeEdge(int src, int dest)
       Delete the edge from the graph.
### public int nodeSize()
       return the number of vertices (nodes) in the graph.
### public int edgeSize()
       return the number of edges (assume directional graph).
### public int getMC()
       return the Mode Count - for testing changes in the graph.