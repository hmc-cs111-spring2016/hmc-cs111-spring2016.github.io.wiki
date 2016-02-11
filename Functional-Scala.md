## Summary
This class was focused on discussing the rules and guidelines for common Scala functions. We at first discussed how we felt towards Scala after using it briefly for the labs. The remainder of the class was spent demonstrating the variety of ways to define and call functions in Scala, and how it all ties into writing internal DSLs. 

## What can we take away?
Scala is a language of variety, and variety is what internal DSL designers want. In terms of practical knowledge, most of the class was spent learning specific rules and guidelines for Scala functions.

## Specific notes

Functional Scala
* Internal DSL
  * subvert the details of the host language to make it more domain specific
* Is this a DSL?
  * Dance: declarative language for controlling humanoid robot
  * Internal DSL in Haskell
  * WithPart function call followed by two arguments
  * Haskell allows you to omit argument parenthesis
  * :=: binary function, allows two actions can happen simultaneously
  * Haskell allows you to overload operators
  * :+: do this then that
* Ability to take internal DSL programs apart and understand, gain intuition
* Understand the functional building blocks for internal DSLs (in Scala)
  * Functions with no, 0, or 1 parameter
    *Parameterless functions: def one = “The loneliest number”
    * def one: String = “The loneliest number”
    * Type inference makes this unnecessary (not Scala-esque)
    * Takes no arguments (no parenthesis)
    * Body is the string
    * Helps us with creating DSLs, in OOP helps us change implementation without changing interface
    * Uniform access principle - access information about an object regardless of whether that access is through     a function or field
    * Cannot call one(), must be one (suggest functionality only)
  * Zero parameter functions: def two() = one + “ since the number one”
    * Call with either two() or two
    * More flexibility
    * Make decision as a DSL designer whether you want zero param or parameterless
    * In pure Scala, 
      * def doSomething() = println(“hi!”) > def doSomething = println(“hi!”)
      * doSomething by itself suggests nothing is changing
    * def test(x: Int = 1, y:Int = 2) = x + y
      * test() returns, test throws error
 * One-parameter functions
    * Must be called with parentheses
 * Variables, values, and functions
    * Last thing in body is the result of the expression
    * val test_val = {printLn(“defining test”); 3}
      * Bad Scala, should avoid writing multiple lines for a val
    * def test_val = {printLn(“defining test”); 3}
      * Body evaluated at call
      * Bad Scala, calling function with no parameters that changes something
    * lazy val test_lazy = {printLn(“defining test”); 3}
      * Expression evaluated first time it’s used, not during definition time
      * Type inference will check last line of body for type
 * By-name parameters
    * printThenResult(true)
      * You called? Boolean = true
    * doAndByValue(printThenResult(true)) 
      * Call a function, evaluate its arguments, pass its arguments
      * You called? Boolean = false
    * doAndByName(printThenResult(true))
      * Delay evaluating argument until corresponding parameter name in function is used 
      * Because Scala short circuits, will not print “You called”
      * Does not short circuit if you use bitwise &
      * Good uses: writing tests
         * Binding parameter in tests
         * Delay the execution of test until the test case is actually hit, allow user to still define behavior
      * doAndByName{printThenResult{true}}
         * Equivalent to parentheses for one parameter functions or methods
 * Method calls
   * Infix notation
   * 0.to(10) 
     * Inclusive range from 0 to 10
     * 0.to(3).toList changes from Range to List
   * 0 to 10, 0 to (10)
     * Method that take one parameter do not need parentheses
     * This is how we create operators 
 * Anonymous functions
   * Several ways to define and call anonymous functions
   * (-5 to 5).filter( x > 0) will not work
      * x not defined, needs to be _ 
      * Most verbose way tends to be the safest
 * Partial functions & curried functions
   * (-5 to 5).filter
   * Vague: do I mean filter that takes no parameters, or filter that maybe takes no parameters that I’m using as a value
   * (-5 to 5).filter _
     * returns method
     * val f = (-5 to 5).filter _ 
        * f(_ > 0) returns as intended
     * If Scala can figure out the function is intended to be a value:
        * (1 to 3) foreach println
        * No ambiguity, println must be a function, no underscore needed
        * (1 to 3) foreach println _ works too
* Curried functions are a way to call a function while providing partial information with each call
   *sum3c(10)(20)(30) 

## How might we use today's class to help us with the project?

Today's class provided a foundation for our understanding of Scala. Because we will be using Scala to implement our future DSL project, this class in particular seemed very relevant to our project. More specifically, beyond explaining the semantics of Scala as a programming language, Prof. Ben also explained the motivation behind some design choices the Scala language designers made, and how potential internal DSL designers could take advantage of these design choices. For instance, the flexibility of having a parameterless function and a zero-parameter function provides more design choices for DSL designers. 
## How does it relate to...?
There was quite a bit of overlap in terms of the rules and guidelines for Scala functions with several other programming languages, which makes sense since Scala is both functional and object oriented. If I had to draw a comparison, to me, Scala seems most similar to Python.

## Materials

   + [Scala style guide](http://docs.scala-lang.org/style/method-invocation.html) for calling methods