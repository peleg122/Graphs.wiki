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
               the shortest path algorithm is dijkstra.
               @param rid this robot id.
               @param src this robot source node.
               @param g the graph
               @return

### public void drawScore()
            - drawing the score and time left for each scenario game
              on the client graphic user interface while the game is still running.

### public void refreshDraw()
            -  refreshing the graphic user interface all game long
               while the game is running the robots, score and time is always running or 
               changing position on the graph, in order to see a clean client view we need to 
               refresh it at all time.

### public void run()
            - defining the run method for this game thread