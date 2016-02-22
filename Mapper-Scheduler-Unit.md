Mapper Scheduler Unit (MSU) Keeps models of the application as Task Graph (TG), architecture as Architecture Graph(AG) and routing model as Routing Graph (RG) which it updates based on the current fault configuration of the system. In cases of need for task clustering for reducing search space of the mapping optimization algorithm, a Clustered Task Graph (CTG) model is also kept in MSU.  MSU then maps the application onto architecture under fault configuration received from SHMU via SHM as:

M(App, Arch): TG(V, E) -->  AG(PE(F), R(F), C(F)) 

or:

M(App, Arch): CTG(V, E) -->  AG(PE(F), R(F), C(F)) 

The tool provides some very primitive mapping/scheduling including:

* [Local search](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/Local-Search), [Iterative local search](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/Local-Search)
* [Simulated Annealing](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/Simulated-Annealing)
* [Min-Min](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/Simple-Greedy-Mapping), [Max-Min](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/Simple-Greedy-Mapping)
* [Minimum Completion Time](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/Simple-Greedy-Mapping)
* [Minimum Execution Time](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/Simple-Greedy-Mapping)
* [NMAP](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/NMAP)

***
###Mapping Cost Function
Dierent cost functions are available:
* C1= SD(Makespan of Links) + SD(Makespan of Nodes)
* C2=Max(Makespan of Links) +Max(Makespan of Nodes)
* C3 =C1+C2

where SD stands for Standard Deviation.
