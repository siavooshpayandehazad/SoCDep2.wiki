Available cooling methods:
* Linear: The temperature decreases linearly: 
```python
Temp = ((MaxIteration-Iteration)/MaxIteration)*InitialTemp
```
* Exponential: The temperature decreases exponentially:
```python
nextTemp = CurrentTemp * Config.SA_Alpha
```
* Adaptive:  We define a slope as the slope of linear regression for a window of previous solutions and 
```python
if Slope < Config.SlopeRangeForCooling and Slope > 0: Temp = CurrentTemp * Config.SA_Alpha else: Temp = CurrentTemp
```

Pseudo code for the overall SA:
 
```python
 s = Initial Solution
 CurrentCost = Cost(s)
 BestCost = CurrentCost
 Temp = InitialTemp
 CostMonitor = empty queue
 for i=0 ; i < MaxIteration; i++ :
        s' = find a neighbour solution(s)
        Schedule (s')
        NewCost = Cost(s')
        prob = Metropolis(CurrentCost,NewCost,Temp)  
        if random(0,1) < prob:
               s <--- s'
               CurrentCost = NewCost
        if AdaptiveCooling:    
               add current cost to CostMonitor Queue
               slope = CalculateSlopeOfCost(CostMonitor)
        if NewCost < BestCost then
               BestCost = NewCost
        Temp = NewTemp(InitialTemp, i, MaxIteration, Temp)

```

***
### Available Functions
* OptimizeMapping_SA: applies the simulated annealing optimization algorithm for mapping of the tasks
* NextTemp: Calculates the next temperature 
* CalculateProbability: Calculates the probability of moving to the neighbouring solution
* MoveToAnotherSolution: Finds a neighbour solution from the current solution
* CalculateSlopeOfCost: takes a queue of previous solutions, and applies linear regression to it and returns the slope of the result.

***
### Available Tests


***
### Available Reports