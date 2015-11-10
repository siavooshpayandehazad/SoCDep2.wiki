System Health Monitor Unit is a class has the following parts:
* System Health Map (SHM): which keeps information about permanent faults in the system
* System Health Snapshot: which is a memory that stores a snapshot of the system
* Most Probable Mappings (MPM): a dictionary of mappings along with the fault configuration which the mapping was done based on it

And following methods:
* SetUp_NoC_SystemHealthMap: Sets up SHM according to Architecture Graph and initial "Turns Health" state. In case of having a routing file (see section [about routing file](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/Routing-Graph#how-to-generate-routingfiletxt)), it sets up SHM according to routing file.
* BreakLink: Breaks a link by setting its health to False
* RestoreBrokenLink:  Restores a broken link by setting its health to True
* BreakTurn: Breaks a Turn by setting its health to False
* RestoreBrokenTurn: Restores a broken turn by setting its health to True
* IntroduceAging: reduces the speed of the node
* BreakNode: Breaks a node by setting its health to False
* RestoreBrokenNode: Restores a broken node by setting its health to True
* TakeSnapShotOfSystemHealth: Saves a snapshot of the current Health Map into System Health Snapshot
* RestoreToPreviousSnapShot: Restores the SHM to a previously saved System Health Snapshot
* AddCurrentMappingToMPM: Adds The current mapping of the system to a dictionary called MPM, the key would be the fault configuration of the system 
* CleanMPM: Clears MPM
* UpdateNodeTemp: Updates temperature of the node.

***
###Available Functions
* ApplyInitialFaults
* RandomFaultGeneration
* GenerateFaultConfig
* ApplyFaultEvent

***
###Available Tests
* TestSHM: Includes the following tests (can be used separately):
 * TestBreaking:
 * TestRestore: 
 * TestAging:

***
###Available Reports
* Report_NoC_SystemHealthMap
* DrawSHM
* ReportTheEvent
* ReportMPM
* DrawTempDistribution