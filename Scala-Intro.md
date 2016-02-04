## Summary
We discussed the process of learning a new language and then introduced Scalia as the language we will be building our DSLs in later this semester. We talked about some of Scalia's basic philosophies and then went through a live Scalia demo.

## What can we take away?
Scalia Test will be very useful to test our code. Everything in Scalia is immutable by default. By careful when you let Scalia infer the type of a variable because it may not be what you want. Use Scala build tool so you don't have to manually recompile and run every time you update your code.

## Specific notes
**What are the first things we want to know when learning a language?**
+ How is it similar or different than languages we know?
+ How to write a basic program like "Hello World".
+ If there is documentation and what its format is.
+ Basic syntax. 
+ Paradigms
+ What is it good at/bad at/ commonly used for.
+ Performance.
+ Error Handling.
+ Common conventions and example cases.

**How do we build up expertise in a language?**
+ Use it.
+ Refer to documentation.
+ Tutorials.
+ Look at examples.
+ Stack Overflow!
+ Translate programs from other languages.
+ Read a book.
+ Write common programs like sorts, searches, data structures.

**What's the experience of learning a new language? How does it feel?**
+ Comparison based.
+ Sometimes frustrating, other times liberating.
+ Overwhelming - there are so many unknown terms.
+ Fear - even if it works did you do it the "right" way?
+ I know what I want to say but not how to say it.
+ Generating more questions than answers.

**Why was Scala made?**

Scalia is the only mainstream language meant to implement DSLs. It combines functional and object oriented programming so that you can choose the right tool for the what you are building. Scala stands for **Sca**lable **la**nguage, because is Scala it is easy to start small and then expand. There are many different level of Scala in which you can work and then add more and more.
 
**What is the "Scalia Philosophy"?**

Scala's philosophy seems to be "There is no one right way" (my idea, not something stated in class).
It gives you many different tools and many different ways to accomplish the same thing. You can use functional programming or object oriented programming, mutable variables or immutable variables, and any subset of the testing DSLs to check your code.

**Key points of the Scala Demo**

The default everywhere in Scala is immutability and it is functional by default. Scala does this so that it is easier to reason about a program, there are no side effects of calling a function. 

**Where are the DSLs**

There were three DSLs buried in the Demo:

1. Using Bash in the terminal. This is a DSL that lets us navigate through directories and run other programs from the terminal very easily.
2. sbt is a program that makes testing a program easier because every time you modify your code, sbt recognizes if you re-save and automatically recompiles and runs your program.
3. SalaTest is a collection of DSLs created to test Scala code. Each creator implemented their own idea of what a good test should look like, but all attempt to make testing easier for programmers in Scala.

**Read-eval-print loop (REPL)**

You can write Scala code in the terminal and run it in the same way you can write and run Python code in the terminal.

**Values**

Default data type. This is immutable, so if you use Val x = 1, then x = 2 will throw an error.

**Variables**

User specified data type that makes a variable mutable. Var x = 1, followed by x = 2 will not throw an error. Use this data type if possible!

**Programs**

If you have a program that will do several things you must use 
>Object programName {   def main(args: variableType) = { .... }   }

However, if your program will only be doing one thing, you can use: 
>Object programName extends App{ //main function code no method needed }

**Function syntax**

All functions must be written in an object or a class. If you only plan to ever create one instance of a class, you should make it an object. The program will infer the return type, but you can specify it. If a function is recursive you must specify the return type. You must declare the type of the parameters for a function. Function calls do not require ().

**sbt**

Scala build tool (or sbt) can be run in terminal so that when you save your code, it automatically recompiles and reruns. All you need to do is type ~run so that it reruns continuously.

**Testing**

There is an entire library of different DSLs created to test Scala code, based on different people's perspectives of how the testing should be done. Feel free to make use of one or more to make checking your code easier.


## How might we use today's class to help us with the project?
As we think about developing our own DSL, we need to remember questions that we ask when learning a new language and try to provide answers to these questions for users of our DSL. If possible, we want to remove the frustration that often comes with learning a new language when users know what they want to say but not how to say it. We will be writing our DSLs in Scalia, so we need to understand what we can and cannot do with Scalia, how to test our code. We need pay attention to how Scalia differs from other languages we have used so that we don't create buggy code.

## How does it relate to...?
A working knowledge of Scalia will be useful in many contexts since it is a fairly popular language. The 3 DSLs buried in the demo were Bash used in the terminal which is useful for navigating though your computer and running many different programs and applications; Scalia build tool which continually saves and recompiles your code and would have been very useful to have in CS70; Scalia Test which is a the collection of DSL that could very useful in testing any code we write.

## Materials
   - [[Installing Scala | Installing-Scala]]