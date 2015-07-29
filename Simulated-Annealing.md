#### Some Theory:

**Markov property:** Markov property is referred to the following property of the: system's future state is being only dependant on current systems' state. i.e. the history of how the system got to the current state is irrelevant. mathematically speaking, we have (i dont know at the moment how to insert formula into github wiki... seems there is something wrong with MathJax support at the moment):

`
P[Xi+1= s_l | Xi =s_(l-1), Xi-1 = S_(l-2).... X0 = S_0] = P[Xi+1= s_l | Xi =s_(l-1)]
`

Where S is the state space and Xi defines the state of the system at time or step i. 
In mapping problem that we are tackling, this is certainly the case, since the next state would be by removing one of the tasks from the its current position and placing it on another PE. 

**Time homogeneity:** Since in our case, probability of moving from solution i to solution j is independent of the step i, the _markov process is time homogeneous_.

***

#### Pseudo Code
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

***

####Annealing Schedule:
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
* Markov: decreases the temperature by MarkovTempStep every MarkovNum step, in this case P(t)-the probability matrix-is constant in that period. 
```python
Temp = InitialTemp - (Iteration/Config.MarkovNum)*Config.MarkovTempStep
```

* Aart's Schedule: Based on the annealing schedule proposed in the following paper: "Job Shop Scheduling by Simulated Annealing" by: Peter J. M. van Laarhoven, Emile H. L. Aarts, Jan Karel Lenstra. This schedule decreases the temperature at every K steps by the following formula:
```python
Temp = float(CurrentTemp)/(1+(CurrentTemp*(log1p(Config.Delta)/StdDeviation)))
```
Where StdDeviation is the standard deviation of the cost of K previous steps. K is determined by Config.CostMonitorQueSize. Delta is a user defined constant. lower Delta results in slower annealing process.

* Huang's schedule:  this annealing schedule uses the same cooling formula as for Aart's schedule. The main difference is that in Aart's schedule, the number of steps that the schedule takes before the temperature is changed is fixed. Huang's schedule decides about the number of steps in each fixed temperature dynamically; there are 2 counters, one is counting the accepted moves that have a cost that falls between [Mean(T)-0.5*SD(T), Mean(T)+0.5*SD(T)] where Mean(T) is the average cost of system in the interval in temperature T and SD is the standard deviation of cost of the system in temperature T, and the other counter counts the accepted solutions with a cost that fall out of that range. if first counter reaches its threshold, it is assumed that the system is in quasi-equilibria and can be cooled down. if the second counter reaches the threshold, both counters would be set to zero and the search for quasi-equilibria continues in the same temperature. These threshold values are set by HuangTargetValue in Config file.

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