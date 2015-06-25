Task Graph (TG) is a directed acyclic graph implemented using networkx library(see https://networkx.github.io/).

Nodes in task graph are representing tasks which have the following attributes:
* WCET: Worst Case Execution Time (or in case of soft real time tasks just execution time)
* Criticality: Tasks are divided into several classes. 
    * High critical tasks ('H'), 
    * Gateway To Critical ('GH'), 
    * Gateway to Non-Critical ('GNH'), 
    * Low Critical ('L')
* Cluster: the cluster ID that the task is in, initially None 
* Node: the node ID that the task is mapped on, initially None 
* Priority: not implemented yet
* Distance: 
* Release: Release time of the task 

Edges in task graph are representing communication between tasks which have the following attributes:
* Criticality: Criticality of the communication. an edge would be considered critical if source and destination are both critical or one of them is gate way and the other is critical. Note that edges do not have 'GH', and 'GNH' levels.
* Link: Network Link ID where this edge is mapped on
* ComWeight: Communication weight between two tasks in terms of flits


***
### Available Functions:
* GenerateManualTG:
* GenerateRandomTG:
* GenerateRandomIndependentTG:
* FindSourceNodes: 
* AssignDistance: 
* GenerateTG: 
* CalculateMaxDistance: 

***
### Available Tests: (this is still under TG_Functions)
* CheckAcyclic

***
### Available Reports:
* ReportTaskGraph
* DrawTaskGraph