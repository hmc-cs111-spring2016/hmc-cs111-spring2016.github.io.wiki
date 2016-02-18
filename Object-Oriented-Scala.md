## Summary
_Write a brief summary of what we did today._

We started adding complex numbers (a DSL) to Scala by utilizing Object Oriented features of the language.

## What can we take away?
_Write one or more specific ideas / concepts / skills you took away from today's class._

* Companion objects
* Implicit behavior
* Case classes
* Unary operators
* Incremental development

## Specific notes
_Replace this text with some fairly detailed notes that you took. The notes should roughly follow the order in which we did things in class. Feel free to refer to the slides in the notes._

Before coding anything, we brainstorm design by thinking from user’s perspective:
* How would we want to write complex numbers?
* How would be want to perform operations on them (eg division)?
* rationale: choose syntax/symbols based on: 
	* what Scala users are used to (/)?
	* domain (Unicode division symbol)?
	* what's most explicit/natural language-y (divideBy)?
	* or should we make all of them work?

Packages in Scala: similar to Java but more complex.  Packages and folders don’t need to correspond, packages can be split up into multiple directories, etc
* To use existing package, “import [package directory]”
* To add class to existing package, “package [package directory]”

Inside our “complex” package, we create a class to represent complex number data type. 
* Tip: to get publicly accessible fields, put “val” in front of parameters in constructor.
* Tip: to override methods in Scala, you need the “override” keyword.  <= Helps avoid accidental overrides.

Now we have "val c1 = new Complex(1, 2)"  
To hide “new” keyword when constructing a complex, we have two options:
1. Create companion object.  Inside, we define ‘apply’ method that constructs a new complex.  “def apply(real: Double = 0, imaginary: Double = 0) = new Complex(real, imaginary)”
2. Use a case class (just put “case” in front of class header).  Gives you implicit .equals, free factory method, allows for pattern matching, + other things.  In general, use case classes for classes that define data structures.

We then define + and * functions like we did for the Currency Scala Lab.

*Cool code: after defining add function, we can make ‘+’ also work with: “def + = add_” (but for the sake of legibility don’t do this)*

Now we want to be able to use a negative symbol in front of our numbers.  To achieve this,  “def unary_- = Complex(-1) * this”  
Now we have “val c1 = Complex(1, 2)”, and we can negate c1 with “-c1”

Now we start to add implicit behavior.
* Tip: Whenever adding implicit behavior, think about what the most common case is in the domain.
* To be able to multiply int by complex, we need an implicit conversion from int to complex
	- in companion object, “implicit def intToComplex(i: Int) = Complex(i)”  
* To get "i" to be recognized as imaginary number, "object i extends Complex(imaginary = 1)"
* Now we want “val c1 = 1 + 2i”.  How?? This will forever be a mystery.


## How might we use today's class to help us with the project?
_Write one or more specific thoughts you had about a DSLs project, as a result from today's class._

The material covered in today's class is crucial for anyone who'll be building an internal DSL, especially in Scala.  By defining implicit behaviors, redefining unary operators, etc, we can make data types of our DSL look like built-in data types.  
Since we started from scratch, we also got to see what our development process might look like, from brainstorming -> decent functionality.  


## How does it relate to...?
_Write one or more things you've seen (in other classes, in jobs, in life) that connects to today's class._

This is a tough one, as most of the concepts introduced today were pretty new to me.  When I'm able to come up with something I'll get back to this.

## Materials

We got a couple handouts on OO Scala