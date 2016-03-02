## Summary
_Write a brief summary of what we did today._

## What can we take away?
_Write one or more specific ideas / concepts / skills you took away from today's class._

## Specific notes
_Replace this text with some fairly detailed notes that you took. The notes should roughly follow the order in which we did things in class. Feel free to refer to the slides in the notes._

* We are now covering tools and environments for building external DSL
* External DSLs allow for more flexibility in the syntax of your language
* Elements of parsing
    * Abstract Syntax Trees (AST)
    * Lexing / tokens
        * Want to convert list of Chars to a list of Tokens
        * e.g. "12+3*10" -> [12,+,3,*,10]
        * This simplifies the input and makes parsing it into an AST easier
    * Grammars
    * Ambiguity
        * Could potentially have multiple ASTs (valid parses) for the same program
    * Modularity
    * Case classes / pattern matching
    * Recursive descent
        * One function per non-terminal
* Grammars
    * Start with start symbol
    * Have production rules to convert non-terminals into terminal and non-terminal symbols
    * Can have alternate productions for the same non-terminal (each production is separated by '|')
    * Is this a DSL?
        * "What happens when you run a program in this language?"
            * You get a parser that can be used to evaluate inputs
        * It's like a DSL for DSLs
    * Similar to the regular expressions from homework
    * Scala has support for this built in
        * scala.util.parsing.combinator
        * Parser object extends JavaTokenParsers, value called expr with type Parser[String]
        * In expr function, use '~' to concatenate symbols, '|' to specify alternate productions, and double quotes to specify symbols
        * Can also 
        * Left-recursion is an issue. Don't want to recurse before matching terminal symbols.
            * Can mixin PackratParsers, make function into lazy value, and change type to PackratParser[AST] to largely fix this
* Abstract syntax (trees)
    * Have a sealed abstract class (Expr)
    * Nodes are case classes that extend Expr
        * Data in nodes can be more Exprs or values (e.g. Ints)
* DSLs connect people with computers
    * Person writes the syntax
    * Syntax is then parsed into an intermediate representation (e.g. AST)
        * At this point, the program is represented as data
    * We then interpret the intermediate representation into actions by the computer (semantics)
* Can use Scala to make Parsers to ASTs
    * Use parsers largely like before, but now expr has type PackratParser[Expr]
    * Follow cases with "^^ {...}" to specify how to convert the matched String to an Expr
        * Scala's pattern matching is really helpful here for separating out subexpressions and symbols
* To make the grammar less ambiguous, make "lower-down" operations (non-terminals) have more precedence
    * Break down expr into more non-terminals
    * Intermediate representation can stay the same
* "Why shouldn't we write a program to interpret the original syntax?"
    * Can have stages that take intermediate representations and return optimized intermediate representations
    * Can change interpreting behavior more easily (print AST vs. evaluate it)
    * More modularity / better software engineering practice
    * Makes updating the parser easier
* Scala architecture for languages
    * Start with syntax
    * Can parse syntax into intermediate representation
        * Intermediate representation made of case classes
    * Can compile intermediate representation into syntax or interpret it into semantics

## How might we use today's class to help us with the project?
_Write one or more specific thoughts you had about a DSLs project, as a result from today's class._

## How does it relate to...?
_Write one or more things you've seen (in other classes, in jobs, in life) that connects to today's class._

## Materials