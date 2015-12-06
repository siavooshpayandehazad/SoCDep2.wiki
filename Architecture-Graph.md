Architecture Graph is a directed graph AG(PE(F), R(F), C(F)) where PE(F) is a set of processing elements under fault configuration F, R(F) is a set of Routers under fault configuration F and C(F) is a set of communication links under fault configuration F.  AG is built using networkx library(see https://networkx.github.io/). Each node in graph represents a Processing Element(PE) and a Router in a Network on Chip(NoC) based system. 

Each node has the following attributes: 
* Node: Which represents the Processing Element and contains the following:
   * MappedTasks: list of all the tasks mapped on the node 
   * Scheduling:  is a dictionary of allocated times for tasks
   * Utilization: is an integer that keeps sum of execution time of tasks scheduled on the node, This does not include the slack inserted for each task since the PE is idle
* Router: Which represents the router module in each NoC Tile
   * Unreachable: is a dictionary which keeps the unreachable areas for each port in an entry as a list of rectangles 
   * MappedTasks: Is reserved for later addition of mapping the packets 
   * Scheduling: Is reserved for later scheduling of packets
* Region: string showing the region of the node:
   * 'H': high critical, 
   * 'L': low critical, 
   * 'GH': gate to high critical, <sup>1</sup>
   * 'GNH': gate to non critical region <sup>1</sup> 

Each directed edge is a tuple of (v,u), where v is the source and u is the sink node. Each link has the following attributes: 
* Port:  a pair of ports that shows which port of source node is connected to which port of destination node
* MappedTasks: list of Task Graph(TG) edges that have been mapped on the link
* Scheduling: is a dictionary of allocated times for mapped TG edges


***
### Available Functions:
* GenerateManualAG:  Generates AG from lists specified by user
* GenerateGenericTopologyAG: Generates generic topologies. At the moment supported topologies are:
   * Ring,
   * Line, 
   * 2D Mesh 
   * 2D Torus
   * 3D Mesh 
* GenerateAG: calls GenerateManualAG or GenerateGenericTopologyAG based on user preference
* UpdateAGRegions: Updates the Region field in AG node attributes from following lists in Config file:
   * CriticalRegionNodes Sets the Region to 'H' for the nodes in this list
   * GateToCritical: Sets the Region to 'GH' for the nodes in this list
   * GateToNonCritical: Sets the Region to 'GNH' for the nodes in this list
* ReturnNodeLocation: Takes Node's ID as an integer and returns Cartesian location of the node in (x,y,z) format
* ReturnNodeNumber: Takes a Cartesian location of the node in the format of (x,y,z) and returns Node's ID
* ManhattanDistance
* NodeNeighbors: 
* MaxNodeNeighbors:

***
###Available Tests 
* AG_Test: Provides some basic tests for ReturnNodeLocation and ReturnNodeNumber functions

***
### Available Reports
* DrawArchGraph: Draws AG using matplotlib's pyplot

***
<sup>1. for more information about Gateways please refer to Hollstein, T.; Azad, S.P.; Kogge, T.; Niazmand, B., "Mixed-criticality NoC partitioning based on the NoCDepend dependability technique," in Reconfigurable Communication-centric Systems-on-Chip (ReCoSoC), 2015 10th International Symposium on , vol., no., pp.1-8, June 29 2015-July 1 2015 doi: 10.1109/ReCoSoC.2015.7238094</sup>