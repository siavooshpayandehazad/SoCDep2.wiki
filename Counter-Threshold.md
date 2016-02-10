This approach is an easy software approach for fault classification in SHMU based on the following paper: 
 "A Fault Prediction Module for a  Fault Tolerant NoC Operation" by Silveira, J.; Bodin, M.; Ferreira, J.M.; Cadore Pinheiro, A.; Webber, T.; Marcon, C.

We have modified the approach to be implemented in software. We assume that on each link we have a single error correction scheme for our links. We consider 3 types of counters:
* Counting jobs being executed without faults we call these "health_counters"
* Counting jobs being with fault(s) but being corrected "intermittent_counters"
* Counting jobs being with faults but not being corrected "fault_counters"

there are three threshold values associated with these counters:
* health_threshold
* intermittent_threshold
* fault_threshold

As soon as health_counter for a component reaches health_threshold. all the counters for that component would be reset and the memory location would be freed. If "intermittent_counter" of a component reaches intermittent_threshold, the component would be declared intermittent and would be added to "intermittent_components" list. If fault_counters for a component reaches the "fault_threshold", the component would be declared dead and would be added to "dead_components" list. As long as the component is not registered in intermittent_counters or fault_counters the health_counter will not be registered and increased. The main idea here is to add dynamic re-use of the same memory location for different components upon release from one component and reduce the memory size.

To detect the presence of a packet, SHMU uses the Scheduling information which is available for SHMU. In case of fault free and execution of a scheduled task, the "Health-Counter" would be increased else the other counters would be triggered.

We can generate these counters for routers internal circuits, links and processing elements. There is one switch for each of these choices in Config file.

### Visualizations
The Counters values are visualized in the "Counter_Threshold_Viz" in "GraphDrawings" directory. An example of this visualization for a 3X3 mesh network is shown bellow (with threshold configuration of 4,2,2):

<img src="https://cloud.githubusercontent.com/assets/6337603/12610156/d512baa4-c4ee-11e5-9d4d-afba7540fb77.png" width="400">

For each component in the system the values of the counters are shown at each time stamp. The green values represent health counters and blue and red graphs represent the intermittent and fault counters respectively. each spike in the figure shows an overflow which results in counters reset. 

[Counter-Threshold Architecture Exploration] (https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/CT-Architecture-Exploration) 

#### State Transitions:
on top of this, we can have different transitions between these states:

<img src="https://cloud.githubusercontent.com/assets/6337603/12847018/015c7dee-cc19-11e5-895d-716e576015eb.png" width="400">
