This mapping is based on "Bandwidth-Constrained Mapping of Cores onto NoC Architectures" paper by Srinivasan Murali and Giovanni De Micheli. 

**IMPORTANT NOTE:** For using this mapping, user must make sure that the number of tasks is smaller or equal to the number of the PEs.


The mapping algorithm (NMAP) uses minimum-path routing between the cores in the mesh architecture. The algorithm is based on a heuristic approach which is composed of three phases:

1. An initialization phase, in which the initial mapping is performed.
2. Afterwards, the minimum path computations are done.
3. In the last phase, the initial solution is improved iteratively by pair-wise swapping the vertices of the graph and using invoking the second phase for each pair of mesh nodes.

***
### Available Functions

***
### Available Tests


***
### Available Reports