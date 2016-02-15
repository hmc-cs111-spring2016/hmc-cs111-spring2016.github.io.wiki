## Summary
_Write a brief summary of what we did today._

Control flow! We are talking all about *adding control flow to languages that don't have them* necessarily.

## What can we take away?
_Write one or more specific ideas / concepts / skills you took away from today's class._

Ways to impact control flow in Scala:
- functions/calls/returns
- next-line operators like ;
- loops like while, do/while
- if/else
- comprehensions
- pattern matching and match/case
- goto
- exceptions
- stach smashing and buffer overflows (please don't do this, haha)
- continuations and coroutines

## Specific notes
- We discussed IfThisThenThat as a DSL (spoiler: it's a DSL)

    - ifttt domain: everything that is web reachable

    - The program papers over abstractions of various APIs with another abstraction, to make it easier for people to do exactly what they want.
- We discussed simple techniques for adding fluency, including adding names (for functions), adding whitespace as a control flow method (a la Python), function composition, and method chaining (a la Java).
- We discussed techniques for "hiding the host language", and looked at Scala code as an example. By using infix operators, redefining/overloading operators, and using by-name parameters in Scala (called closures: a block of code whose execution is delayed until some later time), we can hide the "Scala-ness" of Scala. Some languages support this ability more than others.
    - Closures to define control flow structures: we looked at code that was not idiomatic Scala (relying on mutability unnecessarily): a while loop from i = 1 to 10, printing out the even numbers. We wanted to transform "while" to "loop_until" which doesn't exist in Scala. From here we transitioned to today's lab: writing small control flow ideas like "loop_until" in Scala.
## How might we use today's class to help us with the project?
_Write one or more specific thoughts you had about a DSLs project, as a result from today's class._

## How does it relate to...?
This looks a lot like the control flow stuff we did in CS131! Both classes made us think about how to manipulate the way the compiler/interpreter/whatever looks at the code so that a specific order of operations occurs.

## Materials
We used our computers and the lab that Ben posted (is this what this question means?).