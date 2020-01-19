[21:09, 1/19/2020] אמיר - מדמח : # This class representing the vertexes of a graph
 This interface represents the set of operations applicable on a 
  node (vertex) in a (directional) weighted graph.

@author Amir Hoshen & Peleg Zoborovsky
## methods implementation

 ### public int getKey()
	  Return the key (id) associated with this node.
	
### public Point3D getLocation()
	 Return the location (of applicable) of this node, if
	 none return null.
	  
### public void setLocation(Point3D p)	
	 Allows changing this node's location.
	 @param p - new location  (position) of this node.
	
### public double getWeight()
	 Return the weight associated with this node.
	  
### public void setWeight(double w)
	  Allows changing this node's weight.
	  @param w - the new weight

### public String getInfo()
	 return the remark (meta data) associated with this node.

### public void setInfo(String s)	
	  Allows changing the remark (meta data) associated with this node.
	 
### public int getTag()
	  Temporal data (aka color: e,g, white, gray, black) 
	  which can be used be algorithms 
	 
### public void setTag(int t) 
	  Allow setting the "tag" value for temporal marking an node - common 
	  practice for marking by algorithms.
	  @param t - the new value of the tag