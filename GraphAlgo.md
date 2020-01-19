This class represents the set of graph-theory algorithms
which should be implemented

@authors Amir Hoshen & Peleg Zoborovsky & Jessica Blau

## methods implementation

   ### public Graph_Algo() - Empty Constructor

  ###  public Graph_Algo(graph g) - Constructor with graph to initialize from

    
 ###   private Comparator<node_data>

    Comparator to determine what node to take next in Dijkstra algorithm
    the node with the least weight will be the first!
    
    

   ### public void init(graph g)

    initializing the grapg in Grapg_Algo to be the graph in the parameter
    @param g - the graph to be wrapped in the Graph_Algo
    
    
  ###  public void init(String file_name) 

    take a String of the Dir and file name with its extension and creates a Graph object and init it with init(Graph)
    @param file_name - Dir + filename + ".txt" extension
     
    

   ### public void save(String file_name) 

    take a String of the Dir and file name with its extension and saves it to the place specified in the string 
    @param file_name - Dir + filename + ".txt" extension
       
  ###  private void serialize(String file_name)
 
    creates txt file with the Graph Object to later be able to load from 
    @param file_name - dir + file name + .txt
     
    
  ###  private void deserialize(String file_name) 

    Creates Graph object from the saved txt file and then uses init to initialize the Graph_Algo
     
    @param file_name - dir + file name + .txt
     
    

  ###  public boolean isConnected()

    SC - Check if the _graph is Strong Connected by checking each node is reachable from every node
    will take every edge of the first arbitrary node and will try reach every other node it is connected to via
    its neighbors using DFS approach it will check if every node was reached will return false if one of the nodes
    wasn't visited (tag == -1 is not Visited) then it will flip the edges direction and will do DFS again and if
    the node we first selected cant reach one of the other nodes will return false if it could reach every node
    after flipping the edges it will return true (Strong Connectivity)
    @return true if every node is reachable from every node false if otherwise O(|V|+|E|)
     
    
  ###  private void DFS(int key, Graph_Algo g)

    Searches via DFS for the neighbors of the node that was given and will tag them as Visited ( tag == 1)
    works recursively
    @param key - source of the visited node
    @param g   - graph to search in
        
  ###  private void Transpose(Graph_Algo g) 

     Flips the edges direction for the given graph temporary graph will be given via isConnected() method
     @param g - temp graph from isConnected()
     
    
 ###   public double shortestPathDist(int src, int dest)

      Searches for the shortest route from source to destination using Dijkstra algorithm and return the distance
      @param src  - start node
      @param dest - end (target) node
      @return - returns the distance of the path between source to destination node
     
    
  ###  public List<node_data> shortestPath(int src, int dest) 

     Searches for the shortest route from source to destination using dijkstra algorithm and returns a list of nodes
     it was going through from the starting to the destination node
     @param src  - start node
     @param dest - end (target) node
     @return - list of nodes  from the start to the End
    
  ###  public String shortestPathToString(List<node_data> l)

    printing function for visual representation of the route the shortest path is making plus the distance
    @param l - list of nodes from the starting point to the end of the shortestPath(src,dest) function
     
    
   ### public List<node_data> TSP(List<Integer> targets)

      Creates A path of the nodes to go through the targets list where each target is tagged at least once
      with the shortest path (relatively)
     
      @param - targets list where to we must visit
      @return - list of nodes in the path
     
   
  
  ###  public graph copy()
 
      creates new DGraph and with iterators copies its content to the new DGraph
      @return - new freshly made Graph!
     
    
 ###   private void resetVisits()
 
    Private use function in Dijkstra : reset every node to be -1 ( not Visited)
     
    
  ###  private void resetWeights()
 
    Private use function in Dijkstra : reset the weight of each node to be infinity ( MAX.VALUE)
       
    

    
 ###   private void dijkstra(int src) 
    
     Private use function in shortestPath: starting from the source node searching neighbors and computing
     the shortest path from the source to its neighbors and each neighbor to their neighbor
    
      @param src - source node to start with