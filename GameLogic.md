This class uses the algorithms from GraphAlgo to reach the apples and bananas in the shortest time. 

###  public GameLogic(Game_Server game_server, HashMap<Point3D, Fruits> allFruits, HashMap<Integer, Robot> allRobots)
              - Constructor that recieves the game server, the fruits and robots.
                @param game_server - game server of this game
                @param allFruits - all the fruits
                @param allRobots - all the robots

### public void update(Game_Server game_server, HashMap<Point3D, Fruits> allFruits, HashMap<Integer, Robot> allRobots) 
              - updates the whole game.
                @param game_server - updated game server
                @param allFruits - updated fruits
                @param allRobots - updated robots

### public void moveRobots()
              - moves the robots in the game.

### private  int bestNode(int src,List<Integer>destList)
              - Finds the fruit on the closes edge to the robot.
                @param src - where the robot is currently
                @param destList - the path that the robot needs to go through to get to the 
                fruit
                @return - the int of the closes node with a fruit
  