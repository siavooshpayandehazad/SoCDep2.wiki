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
 
### Architecture and Possible Explorations

The method described in "A Fault Prediction Module for a Fault Tolerant NoC Operation" is described in the following block diagram:

<img src="https://cloud.githubusercontent.com/assets/9991252/12756862/4c0a7810-c9de-11e5-9a96-ddc609c1ed9d.png" width="400">

Please note that if 
NE(No Errors) equates to health_threshold value
CE(Corrected Errors) equates to intermittent_threshold values.
DE(Detected Errors) equates to fault_threshold values, All counters would be reset.

In our design exploration experiments, we investigate 3 cases:
#### 1st Case: Doing Everything Centrally
 introduce the following general architecture, which now includes the SHMU block.

<img src="https://cloud.githubusercontent.com/assets/9991252/12756879/5f498056-c9de-11e5-8e3f-5026a6d8561c.png" width="400">

As represented above, instead of having redundant hardware within the Router element we redirect all wires to an on chip SHMU unit. The most straight forward implementation of such an architecture involves such redirection as mentioned earlier, ie. all wires from all links, which are NE, CE and DE are redirected to the SHMU. A more specific visualization is given below.

<img src="https://cloud.githubusercontent.com/assets/9991252/12756884/61beaa6e-c9de-11e5-8060-d8e72fdb1d91.png" width="400">

Although this is a straight forward implementation, it does not necessarily mean it is the best possible solution. As evident, there are many such lines drawn to the SHMU.
 
#### 2nd Case: Minimizing data transfer to SHMU
Minimization of the NE line or not keeping track of the health_threshold value is the next option. However it can be inferred that such a design decision requires more sophistication in the SHMU module. The SHMU module would now need to keep track or deduce NE or rather health_threshold values. This invokes additional overhead such as memory into the SHMU module. The design  of such an architecture is as below.

<img src="https://cloud.githubusercontent.com/assets/9991252/12756888/65d4235e-c9de-11e5-91f8-98945c76a4cd.png" width="400">

#### 3rd Case: Do it locally, but share:
Now, the parameters for efficiency is such SHMU designs are co-related to the lines drawn into the SHMU. A tricky yet, very plausible design would be to use a shared local unit among routers, where previously routed information is now routed to a local shared unit residing say commonly between 4 routers. The abstract design of such an implementation is as given:

<img src="https://cloud.githubusercontent.com/assets/9991252/12756891/6bde6e44-c9de-11e5-8fd8-257fb7c7fcc3.png" width="400">

#### 4th Case: Change the Transitions:
on top of this, we can have different transitions between these states:

<img src="https://cloud.githubusercontent.com/assets/6337603/12847018/015c7dee-cc19-11e5-895d-716e576015eb.png" width="400">
