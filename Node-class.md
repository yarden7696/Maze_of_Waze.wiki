Node class represent the set of operations applicable on a node (vertex) in a directional weighted graph.

Later in the project we will see how using this class we can create a graph.

***

**The class include this methods:**

* **public int getKey() -** return the key (id) associated with this node.

* **public Point3D getLocation() -** return the location (of applicable) of this node, if none return null.

* **public void setLocation(Point3D p)-** allows changing this node's location.

* **public double getWeight()-** return the weight associated with this node.

* **public void setWeight(double w)-** allows changing this node's weight.

* **public String getInfo() -** return the remark (meta data) associated with this node.

* **public void setInfo(String s) -** allows changing the remark (meta data) associated with this node.

* **public int getTag() -** temporal data (aka color: e,g, white, gray, black) ,which can be used be algorithms

* **public void setTag(int t) -** allow setting the "tag" value for temporal marking an node - common
***
