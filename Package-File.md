This file contains some data that config file referes to. 


***
### Turn Model Sets
These are pre-defined sets of turn model that the user can use in the config file. The main poit in defining these turn model is that a turn is defined by the ports inside the router that are being used.
so N2E turn is the turn that connects the north input of the router to east output prot (&#8627;).

* FULL_TurnModel: 
This turn model contains  following 4 clockwise (&#10227;) turns (W2N,N2E,E2S,S2W) and 4 counter-clockwise (&#10226;) turns (E2N, N2W, W2S, S2E).

&#8599; &#8600;          

&#8598; &#8601;          


&#8601;  &#x2196;                 
 
&#8600;  &#8599;        

how ever this turn model is not deadlock free...

* XY_TurnModel: 
This turn model contains  following 2 clockwise turns (N2E,S2W) and 2 counter-clockwise turns (N2W, S2E).

--  &#8600;          

&#8598; --


&#8601;  --                 
 
--  &#8599;        


* WestFirst_TurnModel: The main idea is if the destination is ont the west, first route towards west as long as possible. This turn model contains  following 3 clockwise turns (W2N,N2E,E2S) and 3 counter-clockwise turns: (E2N, W2S, S2E)

&#8599; &#8600;           
                    
&#8598; --               

--  &#x2196;  
  
&#8600;  &#8599;  
       
 
* NorthLast_TurnModel:
* NegativeFirst_TurnModel:
 
***
### SHM Sets
* TurnsHealth_2DNetwork: is a dictionary that has all 8 2D-turns as keys and all their health as values.
* TurnsHealth_3DNetwork: is a dictionary that has all 16 3D-turns as keys and all their health as values.