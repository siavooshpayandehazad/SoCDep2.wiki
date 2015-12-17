This approach is an easy software approach for fault classification in SHMU. 
There are 3 types of counters:
* Counting jobs being executed without faults we call these "health_counters"
* Counting jobs being with fault(s) but being corrected "intermittent_counters"
* Counting jobs being with faults but not being corrected "fault_counters"

there are three threshold values associated with these counters:
* health_threshold
* intermittent_threshold
* fault_threshold

as soon as health_counter for a component reaches health_threshold. all the counters for that component would be reset and the memory location would be freed. If intermittent_counter of a component reaches intermittent_threshold, the component would be declared intermittent and would be added to intermittent_components list. If fault_counters for a component reaches the fault_threshold, the component would be declared dead and would be added to dead_components list. As long as the component is not registered in intermittent_counters or fault_counters the health_counter will not be registered and increased.

We can generate these counters for Routers internal circuits, links and processing elements. There is one switch for each of these choices in Config file.

