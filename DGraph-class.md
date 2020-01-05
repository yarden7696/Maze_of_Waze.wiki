**DGraph class** represents a directional weighted graph. this class is the basis of a road-system or communication network in mind - and support a large number of nodes (over 100,000).

In this class we used the **hashmap** data structure.this data structure is effective because it allows access to an object in a complex o(1).

**We created 2 hashmap:**

HashMap<Integer, node_data> hmN = new HashMap<>();

HashMap<Integer, HashMap<Integer, edge_data>> hmE = new HashMap<>();

The first one stores vertices in it and access to the vertex is done using a key,the second is storing edges when access
to each edge is done by: source vertex key and dest vertex key. the edge will exit from the source vertex.

***

**The class include this methods:**

* **public node_data getNode(int key) -** return the node_data by the node_id

* **public edge_data getEdge() -** return the data of the edge (src,dest), null if none.

* **public void addNode(node_data n) -** add a new node to the graph with the given node_data.

* **public void connect(int src, int dest, double w)-** connect an edge with weight w between node src to node dest.

* **public Collection<node_data> getV() -** this method return a pointer (shallow copy) for the collection representing all the nodes in the graph.

* **public Collection<edge_data> getE(int node_id) -** this method return a pointer (shallow copy) for the collection representing all the edges getting out of the given node (all the edges starting (source) at the given node).

* **public node_data removeNode(int key) -** delete the node (with the given ID) from the graph -and removes all edges which starts or ends at this node.

* **public edge_data removeEdge(int src, int dest)-** delete an edge from the graph,

* **public int nodeSize() -** return the number of vertices (nodes) in the graph.

* **public int edgeSize() -** return the number of edges.

* **public int getMC() -** return the Mode Count - for testing changes in the graph.