Task Graph is a Directed Acyclic Graph (DAG), TG(V,E) where V is the set of tasks in the application and E is a set of edges between tasks that represents dependency and precedence. This graph is implemented using networkx library (see https://networkx.github.io/).

Nodes in task graph are representing tasks which have the following attributes:
* WCET: Worst Case Execution Time (or in case of soft real time tasks just execution time)
* Criticality: Tasks are divided into several classes. 
    * High critical tasks ('H'), 
    * Gateway To Critical ('GH'),<sup>1</sup> 
    * Gateway to Non-Critical ('GNH'), <sup>1</sup>
    * Low Critical ('L')
* Cluster: the cluster ID that the task is in, initially None 
* Node: the node ID that the task is mapped on, initially None 
* Priority: not implemented yet
* Distance: 
* Release: Release time of the task 
* Type: The Task type (either 'App' or 'Test')

Edges in task graph are representing communication between tasks which have the following attributes:
* Criticality: Criticality of the communication. an edge would be considered critical if source and destination are both critical or one of them is gate way and the other is critical. Note that edges do not have 'GH', and 'GNH' levels.
* Link: Network Link ID where this edge is mapped on
* ComWeight: Communication weight between two tasks in terms of flits


***
### Available Functions
* generate_manual_tg: Generates TG from lists specified by user in Config file
* generate_random_tg: Generates Random dependent TG based on user specification in Config file
* generate_random_independent_tg: Generates Random independent TG based on user specification in Config file
* find_source_nodes: Takes a task graph and returns a list of source nodes
* assign_distance: 
* generate_tg: calls generate_manual_tg, generate_random_tg or generate_random_independent_tg based on user specifications in Config file
* calculate_max_distance: 
* tasks_communication_weight: Returns a dictionary with task numbers as keys and total communication relevant to that task as value.
* generate_tg_from_xml: not available... in todo list
* generate_tg_from_dot: Generates a TG from dot file

***
### Available Tests
* CheckAcyclic: Checks if there is a cycle in TG and if so, throws an exception error

***
### Available Reports
* report_task_graph: reports TG in text format
* draw_task_graph: Draws TG using matplotlib's pyplot


***
<sup>1. for more information about Gateways please refer to Hollstein, T.; Azad, S.P.; Kogge, T.; Niazmand, B., "Mixed-criticality NoC partitioning based on the NoCDepend dependability technique," in Reconfigurable Communication-centric Systems-on-Chip (ReCoSoC), 2015 10th International Symposium on , vol., no., pp.1-8, June 29 2015-July 1 2015 doi: 10.1109/ReCoSoC.2015.7238094</sup>