## Summary
<!--_Write a brief summary of what we did today._-->

Today we continued learning about the different types of abstraction in used in defining data structures in Scala. Specifically we learned the differences and hierarchy between more abstract and concrete constructs and how to use them.

## What can we take away?
<!--_Write one or more specific ideas / concepts / skills you took away from today's class._-->

Reuse code as much as possible inheriting general properties from appropriate more abstract constructs.

## Specific notes
<!--_Replace this text with some fairly detailed notes that you took. The notes should roughly follow the order in which we did things in class. Feel free to refer to the slides in the notes._-->

More Abstract to More Concrete:
 * abstract class (all methods are abstract) => abstract method def (no implementation)
 * trait (usually defines behavior)
 * case class (usually defines data)
 * class (defines data & behavior) => method def (implementation)
 * object (all data & behavior available) => method (callable)

Thin Interface: Writing minimalist interfaces to keep concepts as abstraction as possible for as long as possible. This means you can implement new functionality by simply implementations for the abstract fields provided by the thin interface. This is also beneficial since it means more abstract declarations will requires more typing than their concrete counterparts making the extra writing needs to be done less often (i.e. more abstract structures can be reused more than more concrete structures).

Mixin: Including new behavior in classes via traits. Can be done orthogonality (i.e. so their is no implementation collisions) or with overrides (i.e. regular console logger vs color console logger in class). You can see some more information [here](http://www.scala-lang.org/old/node/117).

abstract override: Think of it as 1 keyword! Technically a combination of a Thin Interface and Mixin. Allows "virtual-like" super method overrides. See timestamp example from class!

## How might we use today's class to help us with the project?
<!--_Write one or more specific thoughts you had about a DSLs project, as a result from today's class._-->

All of these features help us define code structure and inheritance. When defining a DSL, whether internal or external, making use of reusable behavior is necessary to for a good implementation.

## How does it relate to...?
<!--_Write one or more things you've seen (in other classes, in jobs, in life) that connects to today's class._-->

These traits provide similar functionality to a code paradigm called Component Programming. In the past, I've used Component Programming to inherit behaviors in game design. In reality, these similarities exist because both traits and component programming are paradigms for good object oriented design.

## Materials
