## Summary
We started looking at traits in Scala, with a motivating example of logging errors and other messages.

## What can we take away?
A trait is somewhere between a full class and an abstract class/interface. The key points to remember are that it's possible to extend more than one trait, traits can't be instantiated, and they _can_ include implementation code.

## Specific notes
These notes basically follow the structure of the handout from class today.
### Properties
Properties are syntactic sugar for getter and setter methods. They allow users to write code that looks like direct field access/assignment but which actually calls the appropriate accessor. If we want to use properties in Scala (and we might find this helpful for our projects so I'm putting it here) we first of all need to make the field that actually stores the data private. A getter method can just be a parameterless function that returns the value stored in the private field. Setters have somewhat unusual syntax; the example we looked at in class was
```Scala
def widgetsInStock_=(newValue: Int) = {
    require(newValue >= 0, "Out of Stock")
    inStock = newValue
}
```
Specifically, `inStock` was the name of the private data member, and the getter and setter were both called `widgetsInStock`. So we could write lines like
```Scala
val foo = widgetsInStock
```
and
```Scala
widgetsInStock = 10
```
and both work.

##### What benefits does this approach have?
Properties are nice because they separate implementation from interface without looking like it. They didn't help us with error logging today, though.

### Logging as a method
We can just write a method called `log` and call it when we throw an exception (in this case it just printed to the console but we looked at other possible functionality later in class). This is really not a great approach, not the least of all because then we'd have to write separate log functions every time we write a class that needs logging behavior.

### Logging in a separate class, using inheritance
In this approach we make a separate class that has the log method (and potentially other logging behavior). Then when we need logging behavior we inherit from that class.

##### What benefits does this approach have?
This approach does let you write the logging behavior just once, but it doesn't help if you need to inherit from another base class _and_ want the logging behavior.

### Logging as a trait, using inheritance
When all we had was a single `log` method, the only difference in the code between this and the previous approach was the replacement of "class" with "trait".

##### What benefits does this approach have?
Compared with logging in a separate class, logging as a trait isn't terribly much better if we use inheritance, although in this case we would be able to inherit from a base class as well as the logging trait.

### Logging as a trait, using composition
Rather than extending the logging trait, when a class needs logging behavior we give it a logger. At first this probably seems a ridiculous proposition, since as we've established we can't instantiate traits. However, it is possible to create anonymous objects and have them extend traits, and that's what we do here. First we provide a field to store a logger object in the class that needs the logging behavior, and then we, for example, pass an anonymous object to the constructor. For convenience we might pass that by default, in which case the class signature might look something like this:
```Scala
class Store(initialStock: Int, val logger: Logger = new Logger{})
```

##### What benefits does this approach have?
In the previous approach, since the class inherits from the logger trait, the class _is a_ logger. Sometimes this might make sense but for the most part we only want a class to have logging behavior, and not be of type logger. This approach lets us do just that by getting logging behavior without inheriting it.

### Extending a trait
I forgot to take notes explicitly for this part, but most of the important stuff ended up in my notes for the next section. Feel free to add anything I missed.

### Mixins: Multiple extensions to traits



## How might we use today's class to help us with the project?
_Write one or more specific thoughts you had about a DSLs project, as a result from today's class._

## How does it relate to...?
_Write one or more things you've seen (in other classes, in jobs, in life) that connects to today's class._

## Materials