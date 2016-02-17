### Program  Config
* enable_simulator: if True it enables simulator run
* ProgramRunTime: Defines how long the program should run (in seconds) after the system is set up. This setting along with the MTBF, would define roughly how many faults you will receive during run time 
* DebugInfo: enables basic info reporting on console  
* DebugDetails: enables detailed report in the console  
* LoGDirectory: sets the path to logging directory
* TestMode: if True, activates program tests...
* EventDrivenFaultInjection: if True, runs event driven fault injection
* MemoryProfiler: if True, runs the memory profiler

***
### TG  Config
* TG_Type: user can decide how to generate TG, choices are RandomIndependent, RandomDependent or Manual

For Random TG_Type (either RandomIndependent or RandomDependent):
* NumberOfTasks: Total number of tasks in TG
* NumberOfCriticalTasks: Number of critical tasks in TG  
* NumberOfEdges: Number of dependencies between tasks in TG
* WCET_Range: tasks WCET or execution time range
* EdgeWeightRange: range of communication weight between tasks
* Release_Range: task release time range

The following is only for Manual TG_Type:
* Task_List 
* Task_WCET_List 
* Task_Criticality_List 
* TG_Edge_List 
* TG_Edge_Weight 

***
### AG  Config
* AG_Type: Defines how the tool should generate AG, the choices are: 'Generic','Manual'
* VirtualChannelNum: is not implemented yet
* NetworkTopology: Defines network topology. Available topologies are: 2DTorus, 2DMesh, 2DLine, 2DRing
* Network_X_Size: dimension of the network in X coordinate
* Network_Y_Size: dimension of the network in Y coordinate
* Network_Z_Size: 3D is not implemented yet

For Vertical Link placement optimization:
* FindOptimumAG: if true, runs the VL placement optimization 
* VL_OptAlg: Optimization Algorithm, available choices are: "Local Search", "IterativeLocalSearch"
* AG_Opt_Iterations_LS: Number of Iterations for VL Placement Optimization for local search
* AG_Opt_Iterations_ILS: Number of Iterations for VL Placement Optimization for iterative local search
* VerticalLinksNum: Number of possible Veritcal Links to place

Only for Manual AG_Type:
* PE_List: List of IDs for PEs
* AG_Edge_List: List of edges connecting these PEs
* AG_Edge_Port_List: List of pairs of ports showing which ports are involved in a link connection 

as an example if AG_Edge_List[i] = (1, 2) and AG_Edge_Port_List[i] = (E, W), it means that a link is connecting East out-port of node 1 to West in-port of node 2.

***
### Routing  Config
* UsedTurnModel: Defines the turn model that system is using. User can use one of the turn models from [package file](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/Package-File) or insert it manually. 
* RoutingFilePath: path to the routing file
* SetRoutingFromFile: a boolean, if True, tool uses routing file for setting up the Routing Graph and System Health Map
* FlowControl: The flow control of the router. can be: "Wormhole", "StoreAndForward"

***
### Dark Silicon  Config
*DarkSiliconPercentage: Percentage of cores that are turned off

***
### SHMU  Config
* NumberOfRects: Defines number or rectangles stored per router output for reachability calculation
* ListOfBrokenLinks: A list of links that user would like to break as initial defects of the system
* ListOfBrokenPEs: A list of PEs that user would like to break as initial defects of the system
* ListOfBrokenTurns: A dictionary of Turns that user would like to break as initial defects of the system
* ListOfAgedPEs: A dictionary of PEs that user would like to speed down at the beginning 

***
### Clustering Config
* Clustering_Optimization: If False, turns the clustering off. In this case, each cluster would only contains one Task. This is equivalent of not performing clustering.
* ClusteringIteration: The number of iterations for clustering local search algorithm
* Clustering_CostFunctionType: can be:
  * 'SD' = Com_Weight_SD + Node_Util_SD
  * 'SD+MAX' = Com_Weight_SD + MaxComWeight + Node_Util_SD + MaxNodeUtil
  * 'MAX' = MaxComWeight + MaxNodeUtil
  * 'MAXCOM' = MaxComWeight
  * 'AVGUTIL' = sum(ClusterUtilization)/len(ClusterUtilization)
  * 'SUMCOM' = sum(CommunicationWeight)   
* ClusteringOptMove: Type of Move for Clustering optimization can be: 
  * RandomTaskMove: randomly chooses a task from a cluster and moves it to another random cluster
  * Swap: randomly chooses a 2 tasks from 2 clusters and Swaps them

***
### Mapping Config
* Mapping_Function: The mapping algorithm to be used by the system, the choices are: 'MinMin', 'MaxMin', 'MinExecutionTime', 'MinimumCompletionTime', 'NMAP', 'LocalSearch', 'IterativeLocalSearch' and 'SimulatedAnnealing'
* LocalSearchIterations: Number of iterations for local search mapping (used in LocalSearch and IterativeLocalSearch mappings)
* IterativeLocalSearchIterations: Number of times the system runs the local search. 
* Mapping_CostFunctionType:
* DistanceBetweenMapping: 
* MaxNumberOfIterations: is the total number of steps in the optimization process

####Simulated Annealing options:
The following are the general config for SA.
* SimulatedAnnealingIteration: number of iterations in simulated Annealing optimization. can be used as termination criteria.
* SA_InitialTemp:  the initial temperature for Simulated Annealing mapping optimization
* SA_StopTemp: can be used as termination criteria.
* SA_ReportSolutions: if True, prints the moves information to console
* TerminationCriteria: Decides about termination criteria of the SA. available choices are: 'IterationNum', 'StopTemp'
* SA_AnnealingSchedule: the cooling method for SA. available choices are: 'Linear','Exponential', 'Adaptive', 'Markov', 'Logarithmic', 'Aart'

for each different Schedule, please check the config under its name in the following sub-sections:

##### Linear Schedule
the temperature decreases with the following slope: -(SA_InitialTemp/SimulatedAnnealingIteration)
* SimulatedAnnealingIteration: number of iterations in simulated Annealing optimization.
* SA_InitialTemp:  the initial temperature for Simulated Annealing mapping optimization.

#####Exponential Schedule
* SA_Alpha: The cooling factor for Exponential and Adaptive cooling

#####Adaptive Schedule
* CostMonitorQueSize: is the size of the queue that keeps track of solution costs. Queue will act like a FILO. 
* SlopeRangeForCooling: in each cooling step a linear regression would be applied on CostMonitor queue. if the slope of the line is between zero and SlopeRangeForCooling, SA starts cooling with rate of alpha.
* MaxSteadyState: Maximum allowed number of steps without improvement

#####Markov's Schedule
* MarkovNum: Number of steps in each temperature
* MarkovTempStep: Temperature decrease in each step

#####Logarithmic's Schedule
* LogCoolingConstant: cooling constant 

#####Aart's Schedule
* Delta: constant for Aarts annealing schedule. lower delta results in slower annealing process.
* CostMonitorQueSize: Fixed number of iterations for each temperature step. the queue will be flushed every time it gets full.
* SA_Alpha: in case of standard deviation of CostMonitor being zero, the schedule cools down with rate SA_Alpha

#####Huang's Schedule
* Delta: constant for Huang's annealing schedule. lower delta results in slower annealing process.
* HuangAlpha:
* HuangN:
* HuangTargetValue1: this is the threshold values for Huang's annealing schedule's counter 1.
* HuangTargetValue2: this is the threshold values for Huang's annealing schedule's counter 2.
* CostMonitorQueSize: Since there is no guarantee that Huang's Schedule terminates, these are the maximum number of steps that is allowed in one temperature, In this case, Huang's schedule would act like Aart's Schedule. the queue will be flushed every time it gets full.
* SA_Alpha: in case of standard deviation of CostMonitor being zero, the schedule cools down with rate SA_Alpha

***
### Scheduling Config
* SlackCount: sets the number of repetitions of the critical tasks (task slack)

***
### System's Fault Config
* MTTF: Mean time to failure in seconds have not used MTTF yet...
* MTBF: Mean time between failures in seconds
* SD4MTBF: standard deviation for Distribution of faults in a normal distribution with mean of MTBF
* fault_counter_threshold: Threshold for the fault counter 
* health_counter_threshold: Threshold for the health counter

***
### Network Partitioning Config
* EnablePartitioning: boolean that decides if the partitioning is happening
* CriticalRegionNodes: nodes inside the critical region
* GateToNonCritical: gate nodes to non critical region
* GateToCritical: gates to critical region

Guide lines for network partitioning: 

1. Add links to be permanently broken to ListOfBrokenLinks. These links would be: 

   * Links between a 'H' and a 'L' in both directions (this doesn't include gateways)
   * outgoing links of from a 'L' node to a 'GNH' 
   * outgoing links from 'GH' nodes to 'L' 

2. append to VirtualBrokenLinksForNonCritical:

  * outgoing links from 'GH' to 'H' nodes
  * outgoing links from 'GNH' to 'H' nodes

3. append to VirtualBrokenLinksForCritical:

  * outgoing links from 'GNH' to 'L' nodes

***
###  PMCG Config
* GeneratePMCG: enables PMC graphs generation
* OneStepDiagonosable: if True, tool generates One Step Diagnosable graphs. if False, it generates Sequentially diagnosable PMC Graph
* TFaultDiagnosable: int number, if set to None, would use (n-1)/2
* NodeTestExeTime: Execution time required for each test
* NodeTestComWeight: Communication weight of each test data transfer

***
###  Visualization Config
* GenMappingFrames: Generates a frame for each step calculation in the optimization process 
* FrameResolution: Resolution of the frames (in dpi) generated for animation. if set to a number bigger than 50, the task numbers are also written on the tasks. For below 50, its not visible so it doesn't get printed. 