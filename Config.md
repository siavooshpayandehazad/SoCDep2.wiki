### Program  Config
* ProgramRunTime: Defines how long the program should run (in seconds) after the system is set up. This setting along with the MTBF, would define roughly how many faults you will receive during run time 

***
### TG  Config

***
### AG  Config
* AG_Type:
* VirtualChannelNum: is not implemented yet
* NetworkTopology 
* Network_X_Size: dimension of the network in X coordinate
* Network_Y_Size: dimension of the network in Y coordinate
* Network_Z_Size: 3D is not implemented yet

Only for Manual AG_Type:
* PE_List: List of IDs for PEs
* AG_Edge_List: List of edges connecting these PEs
* AG_Edge_Port_List: List of pairs of ports showing which ports are involved in a link connection 

as an example if AG_Edge_List[i] = (1, 2) and AG_Edge_Port_List[i] = (E, W), it means that a link is connecting East out-port of node 1 to West in-port of node 2.

***
### Routing  Config

***
### SHM  Config

***
### Clustering Config

***
### Mapping Config

***
### Scheduling Config
* SlackCount: sets the number of repetitions of the critical tasks (task slack)

***
### System's Fault Config
* MTTF: Mean time to failure in seconds have not used MTTF yet...
* MTBF: Mean time between failures in seconds
* SD4MTBF: standard deviation for Distribution of faults in a normal distribution with mean of MTBF

***
### Network Partitioning Config