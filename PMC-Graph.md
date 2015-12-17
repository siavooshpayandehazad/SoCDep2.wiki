PMC-Graph:
Is a directed graph implemented using networkx library (see https://networkx.github.io/). This implementation is based on 1967 research paper: "On the Connection Assignment Problem of Diagnosable Systems", by FRANCO P. PREPARATA, GERNOT METZE  AND ROBERT T. CHIEN. 

Based on PMCG, we generate a Test Task Graph (TTG) which is acyclic directed graph. This graph can be later on scheduled on the networked PEs.  

***
### Available Functions:
* GenerateOneStepDiagnosablePMCG:
* GenerateSequentiallyDiagnosablePMCG: 
* GenerateTestTGFromPMCG:
* InsertTestTasksinTG: Takes PMCG and adds the TTG tasks to TG as Test Tasks
* RemoveTestTasksFromTG
* MapTestTasks: 

***
### Available Tests:

***
### Available Reports:
* DrawPMCG:
* DrawTTG: