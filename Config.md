### Program  Config
* ProgramRunTime: Defines how long the program should run (in seconds) after the system is set up. This setting along with the MTBF, would define roughly how many faults you will receive during run time 

***
### TG  Config

***
### AG  Config
* AG_Type: Defines how the tool should generate AG, the choices are: 'Generic','Manual'
* VirtualChannelNum: is not implemented yet
* NetworkTopology: Defines network topology. Available topologies are: 2DTorus, 2DMesh, 2DLine, 2DRing
* Network_X_Size: dimension of the network in X coordinate
* Network_Y_Size: dimension of the network in Y coordinate
* Network_Z_Size: 3D is not implemented yet

Only for Manual AG_Type:
* PE_List: List of IDs for PEs
* AG_Edge_List: List of edges connecting these PEs
* AG_Edge_Port_List: List of pairs of ports showing which ports are involved in a link connection 

as an example if AG_Edge_List[i] = (1, 2) and AG_Edge_Port_List[i] = (E, W), it means that a link is connecting East out-port of node 1 to West in-port of node 2.

***
### Routing  Config
* UsedTurnModel: Defines the turn model that system is using 
* RoutingFilePath: path to the routing file
* SetRoutingFromFile: a boolean, if True, tool uses routing file for setting up the Routing Graph and System Health Map

***
### SHM  Config
* NumberOfRects: Defines number or rectangles stored per router output for reachability calculation
* ListOfBrokenLinks: A list of links that user would like to break as initial defects of the system
* ListOfBrokenPEs: A list of PEs that user would like to break as initial defects of the system
* ListOfBrokenTurns: A dictionary of Turns that user would like to break as initial defects of the system
* ListOfAgedPEs: A dictionary of PEs that user would like to speed down at the beginning 

***
### Clustering Config
ClusteringIteration: The number of iterations for clustering local search algorithm

***
### Mapping Config
* Mapping_Function: The mapping algorithm to be used by the system, the choices are: 'MinMin', 'MaxMin', 'MinExecutionTime', 'MinimumCompletionTime', 'LocalSearch', 'IterativeLocalSearch'
* LocalSearchIterations: Number of iterations for local search mapping (used in LocalSearch and IterativeLocalSearch mappings)
* IterativeLocalSearchIterations: Number of times the system runs the local search. 

***
### Scheduling Config
* SlackCount: sets the number of repetitions of the critical tasks (task slack)

***
### System's Fault Config
* MTTF: Mean time to failure in seconds have not used MTTF yet...
* MTBF: Mean time between failures in seconds
* SD4MTBF: standard deviation for Distribution of faults in a normal distribution with mean of MTBF

***
### Network Partitioning Config