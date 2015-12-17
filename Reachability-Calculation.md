Reachability calculation is based on the paper "NoCDepend: A flexible and scalable Dependability Technique for 3D Networks-on-Chip". The basic idea is to store information about non-reachable areas in the output ports of the router. How ever the implementation is different compared to the algorithm in the paper. 

In our tool, we are using [Routing Graph](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/Routing-Graph)s to see if a destination is reachable via a certain port of the router. This is a more general solution designed for non-minimal path routing schemes based on a turn model. 

Note: This method still works for X-Y or Y-X routing. Since it is based on a turn model, but does not support minimal path adaptive routings at the moment.


***
###Available Functions
* calculate_reachability
* IsDestinationReachableViaPort
* IsDestReachableFromSource
* HowManyPathsFromSource: returns number of simple paths from source to destination
* OptimizeReachabilityRectangles
* MergeNodeWithRectangles
* is_node_inside_rectangle
* MergeRectangleWithNode
* ClearReachabilityCalculations
* calculate_reachability_with_regions
* ReachabilityMetric: returns the ratio of sum of number of number of paths to each nodes for each node to all possible reachable case (where each node can reach all other nodes)

***
###Available Tests
* ReachabilityTest:

***
###Available Reports
* ReportGSNoCFriendlyReachabilityInFile
* ReportReachability
* ReportReachabilityInFile