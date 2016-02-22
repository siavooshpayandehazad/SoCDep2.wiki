The simulator is written using simpy (see [simpy Page](https://simpy.readthedocs.org/en/latest/)).

The important point about this simulator is that it is not designed to run stochastic scheduling scenarios. At the moment user can use XY or XYZ or any other combination (as long as it is deterministic) to use the simulator. Later we have to define our criteria to choose the most reasonable case in stochastic scenarios. 

The simulator generates 1 process for Fault injector and separate processes for each PE and Router and Link.