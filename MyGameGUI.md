This class draws the game, meaning the graph, robots, and fruits. As well as enters the level of the game wanted by the user. 

## Method implements:

### public MyGameGUI()
             - creating the first view of client graphic user interface.

### private void initGame(int gameNumber)
             - initializing this game by a client choice scenario
               @param gameNumber is the scenario.

### private void linearTranspose()
             - transposing x and y scale for the gui from the graph world.

### public void drawGraph()
             - drawing this graph nodes.

### public void drawRobot()
             - drawing robots on the graph.

### public void drawFruit() 
             - drawing fruits on the graph.

### private void moveRobots(game_service game2, DGraph gg)
             - moving the robots on the gui, printing the scenario log.
               @param game2
               @param gg is a directed graph.

### private int nextNodeRoute(int rid, int src, Graph_Algo g)
             - this method is the algorithm of the movement of each robot on the graph.
               using a graph algorithm class to find the shortest path for the robot to move
               the shortest path algorithm is dijkstra,
               hebrew explanation 
(https://he.wikipedia.org/wiki/%D7%90%D7%9C%D7%92%D7%95%D7%A8%D7%99%D7%AA%D7%9D_%D7%93%D7%99%D7%99%D7%A7%D7%A1%D7%98%D7%A8%D7%94).
               english explanation(https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm).
               @param rid this robot id.
               @param src this robot source node.
               @param g the graph
               @return
