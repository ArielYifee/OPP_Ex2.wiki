# Part 1: The game platform - Directed Weighted Graph

In this part you can find algorithms that deal with solving various problems:

1. Connectivity of the graph.
1. The length of the shortest path between two nodes.
1. The list of nodes that are in the shortest path between two nodes.

# Class Method

**class: DWGraph_DS**
**implements directed_weighted_graph **

private method: 

    HashMap<Integer, HashMap<Integer, edge_data>> Edges white;
    HashMap<Integer, HashMap<Integer, edge_data>> Reverse Edges white;
    HashMap<Integer, node_data> Varticals;
    int edgeS;
    int MC;
	
function:

*   public DWGraph_DS() - constructor
*   public node_data getNode(int key) - returns the node_data by node_id
*   public edge_data getEdge(int src, int dest) - returns the data of the edge (src,dest) - O(1)
*   public void addNode(node_data n) - adds a new node to the graph with the given node_data. - O(1)
*   public void connect(int src, int dest, double w) - Connects an edge with weight w between node src to node dest. - O(1)
*   public Collection<node_data> getV() - This method returns a pointer (shallow copy) for the collection representing all the nodes in the graph. - O(1)
*   public Collection<edge_data> getE(int node_id) - This method returns a pointer (shallow copy) for the collection representing all the edges getting out of
    the given node (all the edges starting (source) at the given node). - O(k)
*   public node_data removeNode(int key) - Deletes the node (with the given ID) from the graph - and removes all edges which start or end at this node.     
    This method should run in O(k), V.degree=k, as all the edges should be removed.
*   public edge_data removeEdge(int src, int dest) - Deletes the edge from the graph. - O(1)
*   public int nodeSize() - Returns the number of vertices (nodes) in the graph. - O(1)
*   public int edgeSize() - Returns the number of edges (assume directional graph). -  O(1)
*   public int getMC() -  Returns the Mode Count - for testing changes in the graph.
    
**class: DWGraph_DS**
**implements node_data**

private method:

    geo_location location;
    String Info;
    int key;
    int Tag;
    double Weight;
    int index;
	
function:

*  public Node_Data() - constructor
*  public Node_Data(int n, String s) - constructor 
*  public int getKey() - Returns the key (id) associated with this node.
*  public geo_location getLocation() - Returns the location of this node, if none return null.
*  public void setLocation(geo_location p) - Allows changing this node's location.
*  public double getWeight() - Returns the weight associated with this node.
*  public void setWeight(double w) - Allows changing this node's weight.
*  public String getInfo() - Returns the remark (meta data) associated with this node.
*  public void setInfo(String s) - Allows changing the remark (metadata) associated with this node.
*  public int getTag() - Temporal data (aka color: e,g, white, gray, black) which can be used by algorithms.
*  public void setTag(int t) - Allows setting the "tag" value for temporal marking a node - a common practice for marking by algorithms.
	
**class: Edge_Data**
**implements edge_data**

private method:

    int src;
    int dest;
    int tag;
    double weight;
    String info; 
	
function:

*  public Edge_Data (int Source, int Dest, double  weight) - constructor
*  public int getSrc() - The id of the source node of this edge.
*  public int getDest() - The id of the destination node of this edge.
*  public double getWeight() - return the weight of this edge (positive value).
*  public String getInfo() - Returns the remark (meta data) associated with this edge.
*  public void setInfo(String s) - Allows changing the remark (metadata) associated with this edge.
*  public int getTag() - Temporal data (aka color: e,g, white, gray, black) which can be used by algorithms.
*  public void setTag(int t) - This method allows setting the "tag" value for temporal marking an edge - a common practice for marking by algorithms.
   
**class: DWGraph_Algo** 
**implements dw_graph_algorithms **

private method:

    private static directed_weighted_graph G;
	
function: 

*  public DWGraph_Algo(directed_weighted_graph graph) - constructors
*  public DWGraph_Algo()
*  public void init(directed_weighted_graph g) - Init the graph on which this set of algorithms operates.
*  public directed_weighted_graph getGraph() - Return the underlying graph of which this class works.
*  public directed_weighted_graph copy() - Compute a deep copy of this weighted graph.
*  public boolean isConnected() - Returns true if and only if (iff) there is a valid path from each node to each other node. 
	  NOTE: assume directional graph (all n*(n-1) ordered pairs).
*  public double shortestPathDist(int src, int dest) - returns the length of the shortest path between src to dest. 
	  Note: if no such path --> returns -1
*  public List<node_data> shortestPath(int src, int dest) - returns the the shortest path between src to dest - as an ordered List of nodes.
*  public boolean save(String file) - Saves this weighted (directed) graph to the given file name - in JSON format
*  public boolean load(String file) - This method loads a graph to this graph algorithm.
	  if the file was successfully loaded - the underlying graph of this class will be changed (to the loaded one),
	  in case the graph was not loaded the original graph should remain "as is".
*  public void Reset_Val(directed_weighted_graph g) 
* 	 public void Reset_Weight(directed_weighted_graph g) 
* 	 public void DFS(node_data n) 
* 	 public void TDFS(node_data n)