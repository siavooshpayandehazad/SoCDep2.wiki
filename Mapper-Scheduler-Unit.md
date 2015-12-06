Mapper Scheduler Unit (MSU) Keeps models of the application as Task Graph (TG), architecture as Architecture Graph(AG) and routing model as Routing Graph (RG) which it updates based on the current fault configuration of the system. In cases of need for task clustering for reducing search space of the mapping optimization algorithm, a Clustered Task Graph (CTG) model is also kept in MSU.  MSU then maps the application onto architecture under fault configuration received from SHMU via SHM as:

M(App, Arch): TG(V, E) -->  AG(PE(F), R(F), C(F)) 

or:

M(App, Arch): CTG(V, E) -->  AG(PE(F), R(F), C(F)) 

The tool provides some very primitive mapping/scheduling including:

* [Local search](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/Local-Search), [Iterative local search](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/Local-Search)
* [Simulated Annealing](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/Simulated-Annealing)
* [Min-Min](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/Simple-Greedy-Mapping), [Max-Min](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/Simple-Greedy-Mapping)
* [Minimum Completion Time](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/Simple-Greedy-Mapping)
* [Minimum Execution Time](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/Simple-Greedy-Mapping)
* [NMAP](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/NMAP)

***
###Mapping Cost Function
Dierent cost functions are available:
* C1= SD(Makespan of Links) + SD(Makespan of Nodes)
* C2=Max(Makespan of Links) +Max(Makespan of Nodes)
* C3 =C1+C2

where SD stands for Standard Deviation.

***
### Available Functions
* Mapping
* MakeInitialMapping: randomly assigns clusters to the PEs. the only criteria is to get to a feasible solution. 
* MapTaskToNode
* RemoveTaskFromNode
* AddClusterToNode: trys to add the given cluster to given node, if cant route, returns false
* RemoveClusterFromNode: Removes a cluster from its node, and removing all its mapped connections on the link
* ClearMapping: removes all the mapping information from TG, CTG and AG
* CostFunction: the configurable mapping cost function
* FindUnMappedTaskWithSmallestWCET: descriptive title. at the moment used for greedy heuristics like min-min etc.
* FindUnMappedTaskWithBiggestWCET: descriptive title. at the moment used for greedy heuristics like max-min etc.
* FindNodeWithSmallestCompletionTime: descriptive title. at the moment used for greedy heuristics like min-min etc.
* FindFastestNodes: descriptive title. at the moment used for greedy heuristics like MinExecutionTime etc.
* MappingIntoString: turns a given mapping into a string. basically, it concatenates the PE number where each task is mapped with a space between them into a string. 
* HammingDistanceOfMapping: Returns the hamming distance between two mapping strings 

***
### Available Tests


***
### Available Reports
* ReportMapping
* DrawMappingDistribution: draws distribution of mapped tasks based on the utilization and number of tasks mapped on each PE. looks like some heat-graph.
* DrawMapping: Draws mapped tasks on processing elements for the final chosen mapping. 
* VizMappingOpt: Visualizes the cost of solutions during local search mapping optimization process
* VizCostSlope: Visualizes the slope of the linear regression in a window determined by Config.CostMonitorQueSize
* VizHuangRace: Visualizes the race between Huang's counters during optimization process
* GenerateFrames: Generates a frame based on each step of mapping optimization. later on user can use these frames to build an animation out of this process. would be really helpful for debugging and see effects of cost functions.