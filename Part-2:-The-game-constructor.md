## Part 2: The game constructor

# class: Arena 
This class represents a multi Agents Arena that moves on a graph - grabs Pokemons and avoid the Zombies.

private and public method:

    public static final double EPS1 = 0.001; EPS2 = EPS1 * EPS1; EPS = EPS2;
    private directed_weighted_graph _gg;
    private List<CL_Agent> _agents;
    private List<CL_Pokemon> _pokemons;
    private List<String> _info;
    private static Point3D MIN = new Point3D(0, 100, 0);
    private static Point3D MAX = new Point3D(0, 100, 0);

function:

* public Arena() 
* private Arena(directed_weighted_graph g, List<CL_Agent> r, List<CL_Pokemon> p) 
* public void setPokemons(List<CL_Pokemon> f) 
* public void setAgents(List<CL_Agent> f) 
* public void setGraph(directed_weighted_graph g) 
* private void init()
* public List<CL_Agent> getAgents() 
* public List<CL_Pokemon> getPokemons() 
* public directed_weighted_graph getGraph() 
* public List<String> get_info() 
* public void set_info(List<String> _info)
* public static List<CL_Agent> getAgents(String aa, directed_weighted_graph gg) 
* public static ArrayList<CL_Pokemon> json2Pokemons(String fs) 
* public static void updateEdge(CL_Pokemon fr, directed_weighted_graph g) 
* private static boolean isOnEdge(geo_location p, geo_location src, geo_location dest) 
* private edge_data getEdge(Point3D p, int t)
* private static boolean isOnEdge(geo_location p, int s, int d, directed_weighted_graph g)
* private static boolean isOnEdge(geo_location p, edge_data e, int type, directed_weighted_graph g)
* private static Range2D GraphRange(directed_weighted_graph g)
* public static Range2Range w2f(directed_weighted_graph g, Range2D frame) 


# class: CL_Agent 

private and public method:

	public static final double EPS = 0.0001;
	private static int _count = 0;
	private static int _seed = 3331;
	private int _id;
	private geo_location _pos;
	private double _speed;
	private edge_data _curr_edge;
	private node_data _curr_node;
	private directed_weighted_graph _gg;
	private CL_Pokemon _curr_fruit;
	private long _sg_dt;
	private double _value;

function:
 
* public CL_Agent(directed_weighted_graph g, int start_node)
* public void update(String json) 
* public int getSrcNode()
* public String toJSON() 
* private void setMoney(double v)
* public boolean setNextNode(int dest) 
* public void setCurrNode(int src)
* public boolean isMoving() 
* public String toString() 
* public String toString1() 
* public int getID() 
* public geo_location getLocation() 
* public double getValue()
* public int getNextNode() 
* public double getSpeed() 
* public void setSpeed(double v) 
* public CL_Pokemon get_curr_fruit() 
* public void set_curr_fruit(CL_Pokemon curr_fruit)
* public void set_SDT(long ddtt) 
* public edge_data get_curr_edge() 
* public long get_sg_dt() 

# class: CL_Pokemon 

private and public method:

	private edge_data _edge;
	private double _value;
	private int _type;
	private Point3D _pos;
	private double min_dist;
	private int min_ro;

function:

* public CL_Pokemon(Point3D p, int t, double v, double s, edge_data e)
* public static CL_Pokemon init_from_json(String json) 
* public String toString() 
* public edge_data get_edge()
* public void set_edge(edge_data _edge) 
* public Point3D getLocation() 
* public int getType() 
* public double getValue()
* public double getMin_dist() 
* public void setMin_dist(double mid_dist) 
* public int getMin_ro() 
* public void setMin_ro(int min_ro) 


## Map Game 

//pic of a map game//

<pic of map game>

## Score

| level | moves | grade | agent |
|-------|-------|-------|-------|
|   0   |       |       |       |
|-------|-------|-------|-------|
|   1   |       |       |       |
|-------|-------|-------|-------|
|   2   |       |       |       |
|-------|-------|-------|-------|
|   3   |       |       |       |
|-------|-------|-------|-------|
|   4   |       |       |       |
|-------|-------|-------|-------|
|   5   |       |       |       |
|-------|-------|-------|-------|
|   6   |       |       |       |
|-------|-------|-------|-------|
|   7   |       |       |       |
|-------|-------|-------|-------|
|   8   |       |       |       |
|-------|-------|-------|-------|
|   9   |       |       |       |
|-------|-------|-------|-------|
|   10  |       |       |       |
|-------|-------|-------|-------|
|   11  |       |       |       |
|-------|-------|-------|-------|
|   12  |       |       |       |
|-------|-------|-------|-------|
|   13  |       |       |       |
|-------|-------|-------|-------|
|   14  |       |       |       |
|-------|-------|-------|-------|
|   15  |       |       |       |
|-------|-------|-------|-------|
|   16  |       |       |       |
|-------|-------|-------|-------|
|   17  |       |       |       |
|-------|-------|-------|-------|
|   18  |       |       |       |
|-------|-------|-------|-------|
|   19  |       |       |       |
|-------|-------|-------|-------|
|   20  |       |       |       |
|-------|-------|-------|-------|
|   21  |       |       |       |
|-------|-------|-------|-------|
|   22  |       |       |       |
|-------|-------|-------|-------|
|   23  |       |       |       |
|-------|-------|-------|-------|

