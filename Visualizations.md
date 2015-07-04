The tool generates visualizations of:
* Task Graph (TG): The red nodes are critical tasks, blue nodes are non-critical tasks, orange nodes represent the gateway tasks to critical domain and purple nodes are gateway tasks to non-critical domain. 
![Task graph with gateway insertion](https://cloud.githubusercontent.com/assets/6337603/8509404/3dd81a04-22a9-11e5-9c67-9e1538f0eea4.png)

* Architecture Graph (AG): The red nodes are PEs of critical domain, blue nodes are non-critical PEs, orange nodes represent the gateway PEs to critical domain and purple nodes are gateway PEs to non-critical domain. 
![Architecture graph with partitioning](https://cloud.githubusercontent.com/assets/6337603/8509395/3db68c18-22a9-11e5-88cc-aa623ea09b87.png)

* Routing Graph (RG): Each node in AG is represented with a set of nodes enclosed in a blue circle and a near-by red circle. The ports of the routers are the vertices (nodes) of the graph. The blue circle encloses the ports of the router that are connected to other routers and the red circle encloses the ports to the local node.  The red nodes are the output ports of each router and the blue nodes are the input ports of the router. 
![Routing graph](https://cloud.githubusercontent.com/assets/6337603/8509429/f1dcf69a-22aa-11e5-9300-a186499f3fa4.png)

* pre and post clustering CTG

* Clustering optimization process (solution's cost)
![](https://cloud.githubusercontent.com/assets/6337603/8509398/3db9dfda-22a9-11e5-97c4-285083a210f6.png)

* Mapping optimization process (solution's cost)
 ![](https://cloud.githubusercontent.com/assets/6337603/8509396/3db8f5b6-22a9-11e5-9e04-ef894bec4403.png)

* Distribution of number of tasks mapped on nodes
![](https://cloud.githubusercontent.com/assets/6337603/8509400/3dbb2cc8-22a9-11e5-91b3-145f64dc4fd3.png)

* Distribution of network nodes utilization
![](https://cloud.githubusercontent.com/assets/6337603/8509401/3dd0fba2-22a9-11e5-9862-ad784b115799.png)

* Placement of tasks on network tiles: The tasks (drawn with circles) colors are randomly chosen to make it easier to read and later animate the movement of the tasks during mapping. The squares represent the PEs. The PE coloring is consistent with AG visualization, except for the gray nodes that are the broken nodes. 
![](https://cloud.githubusercontent.com/assets/6337603/8509425/a8bba3b2-22aa-11e5-8abe-f34232132ef2.png)

* Gantt charts of scheduling: The red tasks are the critical tasks, the blue tasks are non critical. orange and purple tasks are gateways (see TG visualization). The gray tasks are the slacks inserted in the scheduling for critical tasks.
![scheduling gantt charts](https://cloud.githubusercontent.com/assets/6337603/8509403/3dd772b6-22a9-11e5-8d9d-56ac5a473dc9.png)

