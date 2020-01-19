# This class represents the edge between vertexes in a graph

 This interface represents the set of operations applicable on a 
 directional edge(src,dest) in a (directional) weighted graph.

@author Amir Hoshen & Peleg Zoborovsky & Jessica Blau
## Metods implementation

### public int getSrc()
             -The id of the destination node of this edge

### public int getDest()
             -The id of the destination node of this edge

### public double getWeight()
             -@return the weight of this edge (positive value).

### public String getInfo()
             -return the remark (meta data) associated with this edge.

### public void setInfo(String s)
             -Allows changing the remark (meta data) associated with 
              this edge. 

### public int getTag()
             -Temporal data (aka color: e,g, white, gray, black), which 
              can be used be algorithms.

### public void setTag(int t)
             -Allow setting the "tag" value for temporal marking an edge 
             - common. practice for marking by algorithms.
             -@param t - the new value of the tag.