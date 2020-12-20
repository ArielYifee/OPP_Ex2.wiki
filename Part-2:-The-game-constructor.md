## Part 2: The game constructor

 ****class: Arena 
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

