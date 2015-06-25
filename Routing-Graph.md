Routing Graph

***

### How To generate RoutingFile.txt:
This file is made to enable user to manually control routing algorithm via turn model in every single router. This file starts with the following 2 lines:

        Ports:
	        N W L E S
	
This will show what are the allowed ports in the network.

**Important note:** Make sure that the Local is in the middle, and opposite directions should have same distance from local. This would be used to construct the direct paths in the router. 

And then the user can push the turns for each router by the following structure:

        Node 0:
	        N2E E2N

These would be the allowed turns on router 0. The path to file should be specified in Config file by setting RoutingFilePath properly.

**Important note:** If the user doesnt specify the turns for a router, the router can NOT route in any direction.