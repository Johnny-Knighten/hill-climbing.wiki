This is an example of creating an optimization problem that will be used by the hill climbing optimization framework. There are three main steps: create a class that represents a possible solution, create a class that generates random solutions, and create a class that represents the problem itself.

## The Example Problem

For this example we will use the problem of optimizing a function. To make this problem more constrained, we will focus on functions with a single independent variable and a single variable ie(the mapping from R -> R). Some example of these types of functions are: f(x)= x^2, f(x)=log(1/x), f(x)=x^4. These function are often referred to as a real valued function with a single variable. To make the problem even more constrained we will only focus on minimization and we will only search for solutions over a range.


## Step 1 - Create A Representation Of A Solution

For this problem a solution is just a random x value, since we are searching for a x value that optimizes the function. To create a representation of the solution we create a class that implements IHillClimbSolution.

Here is the boilerplate(implemented the get and set because it's basic):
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
}
```
## Step 1.1 - Create Method To Generate Next Possible Solutions

Since a solution only contains a single x value there is only two ways to move, increase the x value or decrease the x value. We are going to represent our x value as a double, the big question is how much should we increase or decrease the x value. To make the class more flexible, we will allow the user to specify this amount and call it the step size. This value of step size will be supplied to the constructor.

Here is the constructor:
```java
private double xValue;
private double stepSize;


public OneVarSolution(double xValue, double stepSize) {
    this.xValue = xValue;
    this.stepSize = stepSize;
}

```

Now we will implement the generateNextSolutions() method. We are going to just generate a new OneVarSolution for each direction, so create one for xValue-stepSize and one for xValue+stepSize.

```java
public List<IHillClimbSolution> generateNextSolutions() {
    List<IHillClimbSolution> list = new ArrayList<>();
    list.add(new OneVarSolution(xValue - stepSize, stepSize));
    list.add(new OneVarSolution(xValue + stepSize, stepSize));
    return list;
}
```

## 2 - Create A Class To Create Random Solutions

Since our solution class is really simple, we just need to create a random number and use it to create a OneVarSolution. One thing we will do is introduce a search range to our optimizer. This will allow the user to specify a range of x values to search over. We introduce this now because random solutions need to be generated so they are contained in this range.

Here is the entire class:
```java
public class OneVarSolnGenerator implements IHillClimbSolnGenerator {

    private double minDomain;
    private double maxDomain;
    private double stepSize;
    private Random random;

    public OneVarSolnGenerator(double minDomain, double maxDomain, double stepSize, Random random) {
        this.minDomain = minDomain;
        this.maxDomain = maxDomain;
        this.stepSize = stepSize;
        this.random = random;
    }

    @Override
    public IHillClimbSolution randomSolution() {
        return new OneVarSolution(this.minDomain + this.random.nextDouble() * (this.maxDomain - this.minDomain), stepSize);
    }
}
```