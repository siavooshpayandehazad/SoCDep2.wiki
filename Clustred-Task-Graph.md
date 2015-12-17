Clustred Task Graph (CTG) is a directed graph implemented using networkx library(see https://networkx.github.io/). The main function of this graph is to make the search 
of the mapping algorithm smaller by clustering tasks together. 


***
### Available Functions
* generate_ctg: Generates a clustered task graph without any edges or tasks assigned to clusters. the number of clusters should be the same as the number of nodes in Architecture graph.
* initial_clustering: Randomly assign the tasks to clusters to make the initial solution for optimization
* ctg_opt_local_search: Local Search optimization for reducing the cost of a clustering solution

* add_task_to_ctg: adds a task from TG to a cluster in CTG
* remove_task_from_ctg: removes a task from TG for a cluster in CTG that contains that specific task
* ctg_cost_function: returns the cost of a certain clustering solution
* clear_clustering: removes all the clustering information. 
* remove_empty_clusters: This function is called after the clustering to remove empty clusters from the graph.
* ctg_opt_move: Controls the Optimization moves for CTG optimization
* random_task_move: Randomly chooses one task from CTG and moves it from its cluster to another random cluster
* task_swap: randomly chooses 2 tasks in CTG and swaps them.

***
### Available Tests
* double_check_ctg: double checks the information of CTG with the information in TG. 

***
### Available Reports
* report_ctg: Reports in text format and also Draws CTG using matplotlib's pyplot
* viz_clustering_opt: Visulaizes CTG optimization process 