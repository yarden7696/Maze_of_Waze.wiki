Edge class represents the set of operations applicable on a directional edge(src,dest) in a directional weighted graph.


***


**The class include this methods:**

* **public int getSrc() -** the id of the source node of this edge.

* **public int getDest() -** the id of the destination node of this edge

* **public double getWeight()-** return the weight of this edge (positive value).

* **public String getInfo() -** return the remark (meta data) associated with this edge

* **public void setInfo(String s) -** allows changing the remark (meta data) associated with this edge.

* **public int getTag() -** temporal data (aka color: e,g, white, gray, black) , which can be used be algorithms

* **public void setTag(int t) -** allow setting the "tag" value for temporal marking an edge - common , practice for marking by algorithms.