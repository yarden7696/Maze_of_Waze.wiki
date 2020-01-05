Graph_Algo class represents a "regular" Graph Theory algorithms including this methods: 

***

**This class include the methods :**

* **public void init(graph g) -** init this set of algorithms on the parameter - g.

* **public graph copy()-** compute a deep copy of this graph.

* **public void init(String file_name)-** init a graph from file.

* **public void save(String file_name)-** saves a graph to a file.

* **public boolean isConnected()-** this function checks whether the graph is a strong bond graph and return true <---> (if and only if) there is a valid path from every node to each other node.

* **public double shortestPathDist(int src, int dest)-** the function calculates the shortest path between src and dest and return it.the famous Dijkstra algorithm is used in this function as an helped function.

* **public List<node_data> shortestPath(int src, int dest)-** this function return the shortest path between src to dest - as an ordered List of nodes, if there is no path between theme the function throws exception

* **public List<node_data> TSP(List<Integer> targets)-** computes a relatively short path which visit each node in the targets List.

