This area focuses more on the implementation of the SHMU itself. We start systematically, with State diagrams giving necessary properties. Then we create the FSM implementations of such possible state diagram variations.

NB : Please note current implementation focus only on link defects.

#####Abbr: 
CT - Counter Threshold 

NE - No Error 

CE - Corrected Error ( with hamming codes) 

DE - Detected Error 

NET - No Error Threshold 

CET - Corrected Error Threshold 

DET - Detected Error Threshold 


### State Transitions:

The SHMU can be used to detect transition from Healthy to Intermittent to Faulty based on NE,CE and DE values. For transition to another state there  are necessary threshold values that certain counters(counters keeping track of NE, CE and DE) must attain. Upon immediate arrival in a state there is a reset of all such counters within. ie upon reaching thresholds.


####1. DRNR - Direct,Remain,Non Recyclable type state transition

![State1](https://cloud.githubusercontent.com/assets/9991252/13131745/5a147806-d5f6-11e5-8f2d-ba51a57d4791.png)

Here the idea is that once there is a transition to the faulty state there is no recycling or reuse of that component. We tend to never reuse. 

'Direct' indicates a direct transition from a Healthy state into Faulty state is Possible.
'Remain' indicates the response of Intermittent state to CET, in this case remaining in same state
'Non Recyclable' - refers to the fact that once faulty state attained there is no recycle or change in state. Permanent fault is registered. 

Starting from H (Healthy) if CE attains CET , that is , if Corrected Errors attain a certain Corrected Error threshold the state transitions from Healthy to Intermittent State, and by default resetting all counters. Other wise if DET is attained, that is the Detected Error Threshold,there is a direct jump to faulty, with no chance of coming back. However the transition to Intermittent is not permanent. Upon reaching a certain No Error Threshold,NET, the system is recycled to the Healthy state. Re-iterating this design only recycles intermittent state, variables.

####2. IJNR - Indirect,Jump,Non Recyclable type State Transition

![State2](https://cloud.githubusercontent.com/assets/9991252/13131751/5f184170-d5f6-11e5-82d3-59f289a6edca.png)

Here the 'Indirect' refers to the fact that there is no direct transition from Healthy to Faulty State. There is only a gradual decline. The 'Jump' indicates that Intermittent is transitions to Faulty for CE values as well. The 'Non recyclable' term indicates the trapping of the faulty state permanently. As description for the first  diagram transitions follow same behaviour from say Healthy if chosen as the starting point.

####3. DRR - Direct, Remain, (gradual) Recycle type State Transition
![State3](https://cloud.githubusercontent.com/assets/9991252/13131761/64f532ec-d5f6-11e5-90f4-feae14a0f5dd.png)

'Direct' again here refers to the nature of the transition possibility from healthy to faulty directly. 'Remain' indicates the nature of the Intermittent state to remain as is, when CET is attained. The 'Recycle' indicates there is a possibility of Faulty to return back to Health, but gradually via Intermittent only. So there is not any direct recycle but gradual recylce.

####4. DJN - Direct, Jump, Non Recyclable type State Transition
![State4](https://cloud.githubusercontent.com/assets/9991252/13131765/66d4b7d6-d5f6-11e5-8fb4-e6a8d35207f2.png)

 Again the rules apply.
'Direct' refers to the direct transition possibility of Healthy to Faulty. The 'Jump' indicates the possibility of Intermittent to transition to Faulty upon CE. (Jump is in relation with CE.Occurrence of DET must already be transitioning to faulty. 'Non Recyclable' indicates the incapability of escaping the faulty state.


####5. DJR - Direct, Jump, (gradual) Recycle type State Transition
![State5](https://cloud.githubusercontent.com/assets/9991252/13131767/68d7c820-d5f6-11e5-84ea-27a1a79416b4.png)

This state has all possibilities. 'Direct' ensures the jump from healthy directly to faulty, upon receipt of set Threshold values. 'Jump' indicates the nature of Intermittent state,especially in response to CE, and in this design will transition to faulty. The 'Recycle' enables gradual recycle to Intermittent and further Healthy from the Faulty states with appropriate threshold values. 


### FSM Implementation of the State Diagram Designs

The following descriptions give a precursor to actual VHDL implementations. NE, CE and DE are drawn and fed to respective counters such as NC,CEC and DEC (No Error Counter, Corrected Error Counter and Detected Error Counter). The counters then are compared to threshold values such as NET/CET/DE Threshold values, with Comparator blocks. For instance the NC/ No Error Counter is compared for NET, perhaps for a transition back from Intermittent to Healthy state. All these are then fed to the main FSM. The main FSM keeps track of the actual transition of states between Healthy, Intermittent and Faulty.

Although differences of the State Diagram designs are not much visible in an FSM implementation, certain differences still remain. Similar designs have been clubbed together for convenience.

####1. Implementation Blocks are visibly same for State Diagrams 1 and 3
![fsm1_3](https://cloud.githubusercontent.com/assets/9991252/13131774/75d73678-d5f6-11e5-88ac-58f9fa1f7ec7.png)

####2. Implementation FSM for State Diagram 2
![fsm2](https://cloud.githubusercontent.com/assets/9991252/13131777/77819c52-d5f6-11e5-8c28-46e5e8bb02b2.png)

####3. Implementation FSM for  State Diagram 4 and 5
![fsm4_5](https://cloud.githubusercontent.com/assets/9991252/13131778/791629a2-d5f6-11e5-8ddf-75670ac1dbb0.png)



