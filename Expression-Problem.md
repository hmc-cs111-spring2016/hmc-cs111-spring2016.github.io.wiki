## Summary
_Write a brief summary of what we did today._

## What can we take away?
_Write one or more specific ideas / concepts / skills you took away from today's class._
For extensibility, functional decomposition and case classes are preferable. We can use traits to mix in syntax itself.

## Specific notes
_Replace this text with some fairly detailed notes that you took. The notes should roughly follow the order in which we did things in class. Feel free to refer to the slides in the notes._
* Is this a DSL: the Virtual Glass project, the glass blowing simulator 
    * This guy was hired by MIT and he required that they make a studio for his dad as part of negotiations. What a great guy.
    * Tool that lets you describe how to place glass rods so you know what patterns the glass will make when finished and melted into a specific shape
    * DSL for creative prototyping
    * This DSL is primarily data
* Back to our animal example from last time!
    * (Kangaroos actually make a low grunting or grumbling noise. Just a heads up.)
    * What's the best way to organize this behavior? classes, etc
    * Object decomposition vs functional decomposition
        * Object decomp: Call a method on our animal data. This code has to work equally well for any type of animal we could give
             * If you don't override functionality, immediately an error about not having enough info.
        * Functional decomp: rather than call a method, we pass the animal data to a function. 
             * Describing only data without a lot of extra behavior. 
             * Get toString, pattern matching, etc for free. 
             * Using case classes. If one of these is not defined in our function defs, then we will have a runtime error relating to not being able to pattern match correctly.
    * What if we wanted to extend the world? Either by adding an animal or behavior? 
        * More data, use object. More behavior, use functional.
        * What about both...? Will discuss later!!
    * Sealed classes can't be extended in other places. 
         * Not the same as private. Private means nobody else can use it whereas sealed can be used but can't be extended
* Let's try to extend this code with wildebeest!!!!
    * It eats grazingly and it speaks moo (I don't think that's for real but OK)
    * (apparently they make a "Merrrr" sound)
    * Now, to extend it, we'll have to make our own package to extend
    * And go!
        * OOP: The exact same as how we implemented it in the original package, but just with wildebeest functionality
        * Functional: a bit trickier. Give it a wildebeest case that has a result, otherwise just call the old version of eat and speak. Note that if we added more animals in new packages, we would keep having to have this calls to old versions, which would get quickly obnoxious
     * Moral of the story is that oop is better for adding more data
* What about adding more functionality?
     * Let's give the animals the option to play
     * Functional: just add a new function and then you can call it
     * OOP: Huh. We're is kinda stumped. There is no way to do this and have all the types work out. 
* The expression problem: One person wants to add a new noun, another wants to add a new verb, and a third person wants to safely combine that new noun and new verb
     * Safe means no casting types
     * Helps us to understand how extensible our code is in the dimensions of data and function
     * Functional can extend in both directions, which oop decomp is incapable of
* Solution: the Visitor Pattern...... (entire class groans in response because it is such a pain)
     * have to bake this in for the language to be decomposable
     * whereas you don't have to bake it in for the functional decomp method
     * Scala tries to solve this problem with as few caveats as possible.
* Treatment of data and behavior as interchangeable is strength and achilles heel of CS and math
* So what if we want to combine the play function and wildebeest, we use the functional decomp. 
* WE ARE NOW THE PLAYING WILDEBEESTS!!!!!!!!! (we two-step)
* DSL Takeaways
      * Use traits to mix in syntax (ex Scalatest)
      * We prefer case classes over classes (abstract syntax tree and no visitor pattern)

## How might we use today's class to help us with the project?
_Write one or more specific thoughts you had about a DSLs project, as a result from today's class._
When defining our language, since we really care about the behavior, we can use functional decomp to help organize our ideas that way.

## How does it relate to...?
_Write one or more things you've seen (in other classes, in jobs, in life) that connects to today's class._


## Materials
