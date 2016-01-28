## Summary
This class was focused on fluency and how it relates to language design. We discussed how words and phrases input by users can be translated into a language grammar. This culminated in a lab to design and program an improved interface for the CS5 sound project. 

## What can we take away?
There are many different ways to implement software for a specific task. It is important to balance the amount of time spent on an optimal design versus implementation. At every step of the process, we must consider the user and how they will interact with the finished product.

## Specific notes
* Is this a DSL? Marbulous
  * PL = human + computer
    * Computer = the laws of physics
    * Program = configuration of pieces
    * Program runs when marble is put into system
  * What is impossible?
    * Marble to go up? Defying the laws of physics
    * Program that runs forever
* Fluency
  * Words to grammar (ways to connect functions and algorithms in a sensible linguistic fashion)
    * Closed system under combination of nouns and verbs
    * Gives the user a playground to create more complex things
  * Pieces fit together in many different ways
    * Input things of a certain type, get things out which are also of that type
    * Can we use function calls to make something interesting?
* Lab
  * Use CS5 sound library
  * Make code nicer for someone else to use (AKA add fluency)
  * Make it easy to do multiple transformations to the sound at once
  * Can we make it look nice?
* Discussion
  * Design + programming task
    * What tasks would the user want to do
    * How would the user express that
    * How to make arbitrary number of changes to a file
  * Examples of student modifications to the code
    * Return sounds instead of playing sounds
    * Separate playing and saving sounds into functions
    * Ask for user input in functions that need to take extra parameters
    * Maintains number of arguments
    * Making sounds into objects (sound as a tuple)
    * Current sound becomes a global variable
    * Change UI and make all functions into commands
  * Ways to approach the problem
    * General/complex/whole vs. Specific/simple/pieces
      * Levels of abstraction - everyone thinks differently
    * What should the interface be?
      * Depends on the user
  * Rules vs. intuition - Minimize function calls, repeated code, etc
  * How much time to spend on design?
    * Balance - learn this balance by practice
    * There are two extremes, try to fall somewhere in the middle
  * Recommended approach
    * Start with small pieces
    * Throw it all away
    * Move on to a general design using this experience

## How might we use today's class to help us with the project?
Today's class was a general introduction to thinking about things from a user perspective. It also demonstrated the importance of balancing time between design and implementation. In the final project, it will be necessary to spend enough time experimenting in code instead of spending the entire time focused on design.

## How does it relate to...?
Different parts of the class related to various aspects of life. The fluency lesson is reflected in human interaction. When interacting with another person or designing something intended to interact with another person, it is important for all parties to understand one another (or, in the case of a computer, that the human can use it with minimal difficulty). The design vs. implementation lesson has very practical applications in any homework assignment. It's one thing to think about homework problems but another to actually document the problem set or essay that will ultimately be submitted. Students learn to balance thinking versus implementation through a trial and error process, much like in software design.

## Materials
The work that was done on the lab. Lab files can be found [here](https://github.com/hmc-cs111-spring2016/fluency-lab).