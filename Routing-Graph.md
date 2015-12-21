At the moment all the routing decisions in the tool are made based on a graph called routing graph.
Each router is defined as a set of nodes (one input and one output node for each port direction).

All the links that go inside the router are called "I" and all the links that goes out of the router are called "O". In the figure below you see a simple diagram of the 2D router ports with their naming.
```python
                    N-out  N-in
               _______|____|______ 
              |       O    I      |  
              |                  O|----> E out 
  W in ---->  |I                  | 
              |                  I|<---- E in 
              |                   |
  W out <---- |O                  |
              |                 O/ L-out
              |_____I___O______I/ L-in
                    |   |
                  S-out S-in
```
The connections inside the router are either to/from local, strait lines to the opposite port or turns. The first two cases are automatically made by the tool and the state of the turns are decided by user in Config file or routing file.  
Turns are named with port 2 port naming convention. As an example E2N is a turn that connects input of East port of the router to output of North port.

**Acknowledgement:** The Routing Graph is based on the idea from Thilo Kogge's Bachelor's Thesis: "Graph-based Methods for Property Evaluation of On-Chip Routing Algorithms and Implementation of a scalable Network-on-Chip Dependability Layer"
***

### How To generate RoutingFile.txt:
This file is made to enable user to manually control routing algorithm via turn model in every single router. This file starts with the following 2 lines (for 2D network):

        Ports:
	        N W L E S

This will show what are the allowed ports in the network. In case of 3D network the 2nd line should be replaced with the following:

                U N W L E S D

**Important note:** Make sure that the Local is in the middle, and opposite directions should have same distance from local. This would be used to construct the direct paths in the router. 

And then the user can push the turns for each router by the following structure:

        Node 0:
	        N2E E2N

These would be the allowed turns on router 0. The path to file should be specified in Config file by setting RoutingFilePath properly.

**Important note:** If the user doesn't specify the turns for a router, the router can NOT route any turn and only strait paths would be available and also paths from inputs to local.


***
###Available Functions
* GenerateNoCRouteGraph: Generates RG based on the user's turn model preference in Config file
* GenerateNoCRouteGraphFromFile: Generates RG based on the RouteFile which is fed to the tool by user
* ReportTurnModel: Reports the turn model chosen by user in Config file
* UpdateNoCRouteGraph: Removes/adds a turn or link from/to RG. 
* FindRouteInRouteGraph: finds the possible paths from a node in RG to another node in RG. Used for routing.
* ReturnMinimalPaths: Used for finding minimal path routes in routing graphs. 


***
###Available Tests

***
###Available Reports
* draw_rg: Draws RG for 2D and 3D topologies using matplotlib's pyplot