Clustred Task Graph (CTG) is a directed graph implemented using networkx library(see https://networkx.github.io/). The main function of this graph is to make the search 
of the mapping algorithm smaller by clustering tasks together. 


***
### Available Functions
* AddTaskToCTG: adds a task from TG to a cluster in CTG
* RemoveTaskFromCTG: removes a task from TG for a cluster in CTG that contains that specific task
* CostFunction: returns the cost of a certain clustering solution
* ClearClustering: removes all the clustering information. 
* DeleteEmptyClusters: This function is called after the clustering to remove empty clusters from the graph.
* CTG_OptimizationMove: Controls the Optimization moves for CTG optimization
* RandomTaskMove: Randomly chooses one task from CTG and moves it from its cluster to another random cluster
* TaskSwap: randomly chooses 2 tasks in CTG and swaps them.

***
### Available Tests
* DoubleCheckCTG: double checks the information of CTG with the information in TG. 

***
### Available Reports
* ReportCTG: Reports in text format and also Draws CTG using matplotlib's pyplot
* VizClusteringOpt: Visulaizes CTG optimization process 