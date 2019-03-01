Hill climbing is a local search algorithm used for optimization. The general idea behind hill climbing is simple, we want to search in the direction that gives us the best value. So for maximization we want to follow the direction that gives us a larger value and for minimization the direction that gives us the smallest.

## Local Search/Optimization

Given an initial potential solution(random guess or educated guess) we generate a set of potential solutions by making local changes to the initial potential solution. These new potential solutions are then evaluated to determine how optimal they are. Then the best potential solution(selecting best is dependent on the search algorithm) is selected to continue the search. We then generate the next set of potential solutions from the best potential solution that was just found. The process of generating new potential solutions, scoring them, and selecting the best continues until a optimal solution is found or some termination condition is met.


## Hill Climbing and Hill Climbing With Random Restarts

The Hill Climbing algorithm and its variants are probably the most simple local search algorithms. In Hill Climbing the the potential solution with the highest/lowest score is selected to continue the algorithm. Simply at each phase we select the best then continue the search using the best.

Normal Hill Climbing is very simple but suffers from two issues:
1. Local Maxima/Minima
2. Plateaus

Since Hill Climbing only makes local changes it is possible that the algorithm will get stuck in a local maxima/minima. Local maxima/minimas are maximums or minimums that exist in a specified area but are not the global maximum or minimum(the overall largest/smallest value). You can imagine a function that has two peaks with one higher that the other. Depending on your initial starting point, it is possible that the algorithm will stop searching at the shorter peak. When the algorithm reaches a peak it can't continue because the next set of potential solutions will not be better than the current(if we are maximizing).

Hill Climbing has a similar issue when a plateau is reached. When a plateau is reached at least one potential new solution will have a score equal to the current solution while the others are worse than the current solution. Since the new potential solutions are no better or worse, then search will stop. If you are lucky the plateau will occur at the maximum/minimum, otherwise the algorithm will stop before finding the true maximum/minimum.

To alleviate these problems a variant of Hill Climbing was created called Hill Climbing With Random Restarts. First, we introduce two termination conditions: a desired optimal value and a threshold on the number of iterations the algorithm can run. Now when a solution is found with the desired optimal value the algorithms execution is stopped. If a maxima/minima or plateau is found(that's not the desired optimal value) we randomly create a new solution and begin hill climbing starting at the new solution. The best solution found over all searches is stored in case the desired optimal value is not found. Restarting the search with a new random state allows the Hill Climbing algorithm to escape getting stuck in local maxima/minima and plateaus.