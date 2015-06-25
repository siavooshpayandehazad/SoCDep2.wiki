Architecture Graph is a directed graph built using networkx library(see https://networkx.github.io/). Each node in graph represents a Processing Element(PE) and a Router in a Network on Chip(NoC) based system. 

Each node has the following attributes: 
* MappedTasks: list of all the tasks mapped on the node 
* Scheduling:  is a dictionary of allocated times for tasks
* Utilization: is an integer that keeps sum of execution time of tasks scheduled on the node, This does not include the slack inserted for each task since the PE is idle
* Unreachable: is a dictionary which keeps the unreachable areas for each port in an entry as a list of rectangles 
* Region: string showing the region of the node (can be 'H': high critical, 'L': low critical, 'GH': gate to high critical, 'GNH': gate to non critical region)

Each directed edge is a tuple of (v,u), where v is the source and u is the sink node. Each link has the following attributes: 
* Port:  a pair of ports that shows which port of source node is connected to which port of destination node
* MappedTasks: list of Task Graph(TG) edges that have been mapped on the link
* Scheduling: is a dictionary of allocated times for mapped TG edges