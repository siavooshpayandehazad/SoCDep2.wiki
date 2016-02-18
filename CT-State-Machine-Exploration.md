This area focuses more on the implementation of the SHMU itself. We start systematically, with State diagrams giving necessary properties. Then we create the FSM implementations of such possible state diagram variations.

NB : Please note current implementation focus only on link defects.

#### State Transitions:

The SHMU can be used to detect transition from Healthy to Intermittent to Faulty based on NE,CE and DE values. For transition to another state there  are necessary threshold values that certain counters(counters keeping track of NE, CE and DE) must attain. Upon immediate arrival in a state there is a reset of all such counters within. ie upon reaching thresholds.


##1. RINRF - Recyclable Intermittent, Non Recyclable Faulty type state transition

![State1](https://cloud.githubusercontent.com/assets/9991252/13131745/5a147806-d5f6-11e5-8f2d-ba51a57d4791.png)

Here the idea is that once there is a transition to the faulty state there is no recycling or reuse of that component. We tend to never reuse. 

Starting from H (Healthy) if CE attains CET , that is , if Corrected Errors attain a certain Corrected Error threshold the state transitions from Healthy to Intermittent State, and by default resetting all counters. Other wise if DET is attained, that is the Detected Error Threshold,there is a direct jump to faulty, with no chance of coming back. However the transition to Intermittent is not permanent. Upon reaching a certain No Error Threshold,NET, the system is recycled to the Healthy state. Re-iterating this design only recycles intermittent state, variables.

##2.  




