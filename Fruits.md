This class represents the fruits in this game, apples and bananas.

## Metods implementation

This class has get and set for all the elements within fruit. (_ID, g, edge, value, type, location, dest, src, info, pic, occupied) 

### public Fruits(String jsonSTR)
        - the method creates fruit with all his Properties from a JSON file:
          value of fruit is the value(money) that each robot gets when collecting this fruit.
          type -1 is banana and 1 is an apple.
          position of the fruit.
          @param jsonSTR

### public Fruits(double x, double y, double z, double value)
        - Regular contractor.
          @param x     the x point of the fruit
          @param y     the y point of the fruit
          @param z     the z point of the fruit
          @param value of the fruit

### public Fruits(double x, double y, double z, double value, int type)
        - fruit constructor
          @param x     this fruit position on x axis
          @param y     this fruit position on y axis
          @param z     this fruit position on z axis
          @param value this fruit value
          @param type  (apple(-1) || banana(1))

### public Fruits(Point3D P, double value, int type)
        - fruit constructor.
          @param P     Point3D position on the graph edge.
          @param value this fruit value.
          @param type  this fruit type(apple(-1) || banana(1)).

###  public Fruits(Fruits ot)
        - Copy constractor.
          @param ot create a deep copy of ot fruit

###  public edge_data edgeLocator(DGraph graph)
        - gets the closest edge a fruit is on from the current robot.
          @param graph
          @return the closest fruit edge.
