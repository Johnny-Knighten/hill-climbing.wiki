This is an example of creating an optimization problem that will be used by the hill climbing optimization framework. There are three main steps: create a class that represents a possible solution, create a class that generates random solutions, and create a class that represents the problem itself.

## The Example Problem

For this example we will use the problem of optimizing a function. To make this problem more constrained, we will focus on functions with a single independent variable and a single variable ie(the mapping from R -> R). Some example of these types of functions are: f(x)= x^2, f(x)=log(1/x), f(x)=x^4. These function are often referred to as a real valued function with a single variable. To make the problem even more constrained we will only focus on minimization and we will only search for solutions over a range.


## Step 1 - Create A Representation Of A Solution

For this problem a solution is just a random x value, since we are searching for a single x value that minimizes the function. To create a representation of the solution we create a class that implements IHillClimbSolution.

Here is the boilerplate(implemented the get and set because it's basic as well as toString()):
```java
public class OneVarSolution implements IHillClimbSolution {

    private double score;
    private double xValue;

    public void getXValue() {
        return this.xValue;
    }

    @Override
    public double getScore() {
        return this.score;
    }

    @Override
    public void setScore(double score) {
        this.score = score;
    }

    @Override
    public List<IHillClimbSolution> generateNextSolutions() {
        return null;
    }
    
    @Override
    public String toString() {
        return "X Value - " + this.getXValue();
    }

}
```
## Step 1.1 - Create Method To Generate Next Possible Solutions

Since a solution only contains a single x value there is only two ways to move, increase the x value or decrease the x value. We are going to represent our x value as a double; the big question is how much should we increase or decrease the x value. To make the class more flexible, we will allow the user to specify this amount. We will refer to this amount at the step size. The value of step size will be supplied to the constructor. Also we will account for wanting to only search in a limited range of values. The search range will be defined by a minDomain and a maxDomain.

Here is the constructor:
```java
private double xValue;
private double stepSize;
private double minDomain;
private double maxDomain;


public OneVarSolution(double xValue, double minDomain, double maxDomain, double stepSize) {
    this.xValue = xValue;
    this.stepSize = stepSize;
    this.minDomain = minDomain;
    this.maxDomain = maxDomain;
}

```

Now we will implement the generateNextSolutions() method. We are going to generate a new OneVarSolution for each direction. So create one for xValue-stepSize and one for xValue+stepSize. Also if a solution is generated that goes past the search range we will not add it to the list of new solutions

```java
public List<IHillClimbSolution> generateNextSolutions() {
    List<IHillClimbSolution> list = new ArrayList<>();

    double largerValue = this.xValue + this.stepSize;
    if(largerValue <= this.maxDomain)
        list.add(new OneVarSolution(this.largerValue, this.minDomain, this.maxDomain, this.stepSize));

    double smallerValue = this.xValue - this.stepSize;
    if(smallerValue >= this.minDomain)
        list.add(new OneVarSolution(this.smallerValue, this.minDomain, this.maxDomain, this.stepSize));

    return list;
}
```

## 2 - Create A Class That Creates Random Solutions

Since our solution class is really simple, we just need to create a random number and use it to create a OneVarSolution. To make the generator consistent with the search range and step size, we will generate numbers that are in units of the step size and fit within the search range. This class must implement IHillClimbSolnGenerator.

Here is the entire class:
```java
public class OneVarSolnGenerator implements IHillClimbSolnGenerator {

    private double minDomain;
    private double maxDomain;
    private double stepSize;
    private Random random;
    private int numberOfStepsInSearchRange;

    public OneVarSolnGenerator(double minDomain, double maxDomain, double stepSize, Random random) {
        this.minDomain = minDomain;
        this.maxDomain = maxDomain;
        this.stepSize = stepSize;
        this.random = random;

        this.numberOfStepsInSearchRange = (int) Math.floor((maxDomain-minDomain)/stepSize);
    }

    @Override
    public IHillClimbSolution randomSolution() {
        double randomValue = this.minDomain + this.stepSize * this.random.nextInt(numberOfStepsInSearchRange+1);
        return new OneVarSolution(randomValue, minDomain, maxDomain, stepSize);
    }
}
```

## Step 3 - Create A Class That Represents The Problem

Since this framework is developed using Java 1.8 we can make the problem class flexible and easy to use by representing the function being optimized with a lambda. To do this we first must create a functional interface to represent the desired lambda(takes in a single double and returns a double).

Here is the entire interface:
```java
public interface IOneVariableFunction {
    double getFuncValue(double xValue);
}
```

Now we create the class that represents the problem. This class will implement IHillClimbProblem

Here is the boilerplate:
```java
public class MinimizeOneVar implements IHillClimbProblem {

    private IHillClimbSolution initialGuess;

    @Override
    public IHillClimbSolution getInitialGuess() {
        return this.initialGuess;
    }

    @Override
    public IHillClimbSolution getBestSolution(List<IHillClimbSolution> possibleSolns) {
        return null
    }

    @Override
    public boolean isPeakOrPlateau(IHillClimbSolution currentSolution, IHillClimbSolution newSolution) {
        return false;
    }

    @Override
    public boolean currentBetterThanBest(IHillClimbSolution current, IHillClimbSolution best) {
        return false;
    }

    @Override
    public double scoreSolution(IHillClimbSolution solution) {
        return 0.0;
    }

}
```

Next we will create the constructor. The only other piece of information this class will need is the function being optimized so we will supply it to the constructor.

```java
private IHillClimbSolution initialGuess;
private IOneVariableFunction function;

public MinimizeOneVar(IHillClimbSolution initialGuess, IOneVariableFunction function) {
    this.initialGuess = initialGuess;
    this.function = function;
}
```

To get the best solution out of the list we will find the one with the smallest score since we are minimizing.

Here is the code of a linear scan to find the minimum:
```java
@Override
public IHillClimbSolution getBestSolution(List<IHillClimbSolution> possibleSolns) {
    IHillClimbSolution min = possibleSolns.get(0);
    for(int nextSoln=1; nextSoln < possibleSolns.size(); nextSoln++) {
        if (min.getScore() > possibleSolns.get(nextSoln).getScore()) {
            min = possibleSolns.get(nextSoln);
        }
    }

    return min;
}
```

Next, we must be able to determine if we have found a peak/valley or a plateau in order to terminate the hill climb or trigger a random restart. Since we are minimizing, we have found a valley or plateau if the current solution is less than or equal to the best new solution.

```java
@Override
public boolean isPeakOrPlateau(IHillClimbSolution currentSolution, IHillClimbSolution newSolution) {
    return newSolution.getScore() >= currentSolution.getScore();
}
```

We need a method that compares two solutions and determines if the first is greater than the second. Since we are minimizing the first param is better than the second if it has a smaller score.

```java
@Override
public boolean currentBetterThanBest(IHillClimbSolution current, IHillClimbSolution best) {
    return current.getScore() < best.getScore();
}
```



Finally, we need to be able to score a solution. Score for this problem is just the value of the function after plugging in a solution's x value. We just use the lambda to get the value.

```java
@Override
public double scoreSolution(IHillClimbSolution solution) {
    return this.function.getFuncValue(((OneVarSolution) solution).getXValue());
}
```

## Step 4 - Putting It All Together And Starting Optimization

Here are two examples, one using normal hill climb and the other hill climb with random restarts

Here is an example of using normal hill climb for the function f(x)=x^2:
```java
HillClimbParams params = new HillClimbParams();
params.setMaxIterations(10000);

IHillClimbSolution initialState = new OneVarSolution(-8.0, -10, 10, 1);

IHillClimbProblem problem = new MinimizeOneVar(initialState, (x) -> Math.pow(x, 2));

HillClimb climber = new HillClimb(problem, params);
IHillClimbSolution optimal = climber.optimize();
```

Here is an example of using hill climb with random restarts for the function f(x)=4x^6-5x^2+x-1:
```java
HillClimbParams params = new HillClimbParams();
params.setMaxIterations(1000000);

IOneVariableFunction function = (x) -> 4*Math.pow(x, 6) - 5*Math.pow(x, 2) + x - 1;

IHillClimbSolution initialState = new OneVarSolution(2, -2, 2, .01);

IHillClimbSolnGenerator generator = new OneVarSolnGenerator(-2, 2, .01, new Random());
IHillClimbProblem problem = new MinimizeOneVar(initialState, function);

HillClimbRandRestart climber = new HillClimbRandRestart(problem, params, generator);
IHillClimbSolution optimal = climber.optimize();
```

## Gists Of These Files

Here are links to gists of the files created in this write up:
* [MinimizeOneVar.java](https://gist.github.com/JKnighten/9bbe8b0ece89fffdbb5a0d46d341a0df)
* [IOneVariableFunction.java](https://gist.github.com/JKnighten/6a67da77aab5227b9c8b2ac919d79df1)
* [OneVarSolution.java](https://gist.github.com/JKnighten/db0b347a0703fb9c5887ddc75d8e4997)
* [OneVarSolnGenerator.java](https://gist.github.com/JKnighten/7a9e78a9c8b220edaf5c4a77645fe1cf)

If you have any questions feel free to contact me!