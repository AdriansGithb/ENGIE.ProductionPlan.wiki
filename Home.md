Welcome to the ENGIE.ProductionPlan wiki, I explain here how the alogorithm and code work.

# Core function
## ProductionPlan.Core.Services.ProductionService
### PlanProduction
It is the core function which manages the main part of the process.  
It works as follow :
1. Receives the payload object (from the controller)
2. Calls function "**GetPowerGenerationUnits**" in order to map each powerplant to PowerGenerationUnit object.   
Each object will contain its name, type and efficiency but also its calculated PMin (Minimal production), PMax (Maximal production) and ProductionCostPerMwh.
3. Now that the real production is calculable, we can check the target load feasibility :  
  * If the target load is higher than the sum of all PMax OR if it is less than the minimal producible power value of all the powerplants  
  => it throws an exception because target load is not reachable.
  * Else, 
     * if it is equal to the sum of all PMax  
     => it calls the "**PlanMaximalProduction**" function which sets all powerplants to its maximal production value.
     * Else, the target load is reachable  
     => it calls the "**PlanProductionByMeritOrder**" function which calculates the production needed for each powerplant, by merit order.
4. It returns the results, after checking that : 
    * result is not null or empty, 
    * Planned total amount of power to produce is equal to expected load
    * Powerplants count in result list is equal to powerplants count in received Payload list

***
# Secondary functions, in order of use
## ProductionPlan.Api.Controllers.ProductionPlanController
### Post
Api endoint receiving the payload as json.   
It validates the payload object values and, if it is successful, send the payload object to the core function : PlanProduction.

## ProductionPlan.Core.Services.ProductionService
### GetPowerGenerationUnits
This function maps powerplants from the received model object to PowerGenerationUnit objects.  
This type of object permits to associate some calculated values to each powerplant.

### PlanMaximalProduction
This function sets each powerplant to its maximal production

### PlanProductionByMeritOrder
This function :  
1. Sorts the powerplants by merit order, as follow :   
    * by production cost (/Mwh)  
    * then by Minimal production  
    * and finally by Maximal production (descending)  
2. Calls "**GetAllPossibleCombinations**" function in order to receive all combination of powerplants that can reach the target load.  
The target load is reachable if the sum of all PMax of the powerplants in the combination is higher or equal to the target load, AND if the sum of all PMin is lower or equal to the target load.
3. Calls "**GetBestPossibleCombination**" function in order to find which combination is the most efficient
4. Then returns the results

### GetAllPossibleCombinations
This recursive function 
  * takes each powerplant (as _PowerGenerationUnit_ object)
  * and create all lists of combinations possible with all other powerplants in the received list by calling itself again and again until the last powerplant of the list
  * and then returns a list of all combinations lists possible found

### GetBestPossibleCombination
This function 
1. Sets the production in each possible combination found by :  
    * taking care of keeping the minimal mandatory production for usable powerunits
    * setting the residue of load into each powerunit until the residue equals 0
2. then returns the best calculated combination.  
The best one is the combination which 
    * has the lowest total cost of production
    * and uses the less power units possible
