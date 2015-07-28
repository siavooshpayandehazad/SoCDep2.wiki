The termination criteria for SA is maximum number of steps or reaching temperatures below SA_StopTemp degree. The idea is that we need to have control over exact number of steps to find a good solution. Normally SA has two nested loops but in our case, the temperature loop is embedded into NextTemp function. It supports all the functionalities of two nested loops and provides more control over cooling.
The pseudo code for the overall SA is provided here:
 
```python
 s = Initial Solution
 CurrentCost = Cost(s)
 BestCost = CurrentCost
 Temp = InitialTemp
 CostMonitor = empty queue
 slope = None
 ZeroSlopeCounter = 0
 # Termination criteria: SA has taken MaxIteration steps
 for i in range(0, MaxIteration):        
        s' = find a neighbour solution(s)
        Schedule (s')
        NewCost = Cost(s')
        prob = Metropolis(CurrentCost,NewCost,Temp)  
        if random(0,1) < prob:
               s <--- s'
               CurrentCost = NewCost
        if Adaptive or Markov Cooling:    
               add current cost to CostMonitor Queue
               slope = CalculateSlopeOfCost(CostMonitor)
               if slope == 0:
                  ZeroSlopeCounter += 1
        # Additional termination criteria
        if ZeroSlopeCounter == Config.MaxSteadyState or Temp <= Config.SA_StopTemp:     
                    break
        if NewCost < BestCost then
               BestCost = NewCost
        Temp = NewTemp(InitialTemp, i, MaxIteration, Temp)

```

####Cooling Schedule:
Available cooling methods for SA are:
* Linear: The temperature decreases linearly: 
```python
Temp = ((MaxIteration-Iteration)/MaxIteration)*InitialTemp
```
* Exponential: The temperature decreases exponentially:
```python
nextTemp = CurrentTemp * Config.SA_Alpha
```
* Logarithmic: Temperature decreases proportional to logarithm of number of steps:
```python
nextTemp = Config.LogCoolingConstant * (1.0/log10(1+(Iteration+1))
```
* Adaptive:  We define a slope as the slope of linear regression for a window of previous solutions and 
```python
if Slope < Config.SlopeRangeForCooling and Slope > 0: Temp = CurrentTemp * Config.SA_Alpha else: Temp = CurrentTemp
```
* Markov: decreases the temperature by MarkovTempStep every MarkovNum step
```python
Temp = InitialTemp - (Iteration/Config.MarkovNum)*Config.MarkovTempStep
```

***
### Available Functions
* OptimizeMapping_SA: applies the simulated annealing optimization algorithm for mapping of the tasks
* NextTemp: Calculates the next temperature 
* Metropolis: Calculates the probability of moving to the neighbouring solution based on metropolis algorithm
* MoveToAnotherSolution: Finds a neighbour solution from the current solution
* CalculateSlopeOfCost: takes a queue of previous solutions, and applies linear regression to it and returns the slope of the result.

***
### Available Tests


***
### Available Reports