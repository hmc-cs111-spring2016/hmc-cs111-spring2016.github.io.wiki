## Summary

This class was primarily discussion about definitions of various types of programming languages. We attempted to define DSLs vs regular PLs, as well as some auxiliary terms.

## What can we take away?

There is a lot of gray area between DSLs and general purpose programming languages. While there are definitively languages that fall into both categories, as you get closer to the middle of the spectrum its a lot less clear. There tend to be tradeoffs between components of both types of languages.

## Specific notes

###Group discussion - Break into groups of 3
   - discuss questions on handout (see handout)
   - take notes on handout

###Class discussion - summmary:

What is a programming language?
  - Definition from book - language used by humans to instruct a computer
     + why humans/computer, what is a computer?
     + if its not implemented, does is just have to be intended ot be used on a computer?
  - does it have to be used on a computer?
     + if not, how far can it go?
        - is natural language a computer?
     + human giving instructions to a computer? or other human?
        - e.g. Siri?
  - Does it have to be deterministic/unambiguous?
     + not always, bugs, etc.
     + Are humans deterministic?
     + Can think about it as different humans are different computers?
     + lack of formality in english
  - Formality - languages are specified in terms of fformality/abstraction
     + e.g. english is not

What is a DSL?

 - A kind of programming language
 - generally not turing complete
     + can be a good indicator, but not perfect rule
 - Design intent plays a role
     + but not a permanent distinction
 - But more important is how the language is used
     + e.g. Latex, is turing complete, but is used as a  DSL
 - What does it mean to be specific to a domain?
     + What even is a domain?
     + no set rule for this
 - is Latin a DSL?
     + domain is academia/special interest
     + not general purpose anymore
 - Focus on what things are easy to do with a language, not what's possible
     + e.g. latex
 - look at user behavior - should indicate what is easy and worth doing with the language
     + how to classify user behavior
 - issue - prolog, some things are easy, but its probably not domain specific
      + is java a dsl for object oriented things
      + have to restrict what a domain is considered to be

###Definitions:

General Purpose language
  - PL meant to be able to create large varieties of kinds of software

Host language
   - The language that is used to implement the dsl.
     + e.g. tex is the host language for latex, c is the host language for tex
        - then x86/ARM, etc
   - don't often use host language to talk about non-dsls

Internal DSL
  - about implementation details of dsl
  - definition in reading - about restricting existing host language
  - Nice, because don't have to worry about the implementation details
  - as long as its good for the user

External DSL
  - about implementation details of dsl
  - often harder to implement - have to write own parser, compiler, etc
  - Usually can recognize it by its own language elements, so implmentor had to write a parser

Implementor
  - Person writing the dsl in the host language

User
  - Person using the DSL that the implementor wrote
  - often a tradeoff between the implementor and the user

General ideas from definitions:
 - Be permissive in discussions re: what is a PL vs DSL
    + for PL, be permissive in what a computer is
    + for DSL, something beyond the way we structure code
 - Probably not going to get a set definition for DSL vs PL
 - Processing in Java - where is it?
 - Theme of class - gray area and spectrum where distinction is hard
    + not really an issue, its nice to have distinctions at first, but not necessary to be clean in the real world

Spectrum of DSL-ness:
  - Ask these questions (on slides)
    + is it a PL?
    + what does a program look like
    + what happens when it runs?
    + whats easy/hard/impossible?

When coming up with new DSLs, think about these in terms of what you want to do with the language

Context Free Discussion:
  - is it a PL?
     + yes
  - what does a Program look like?
     + series of rules for drawing shapes
     + terminal symbols - specific shapes (preset)
     + Has to have "startshape"
  - What happens when program runs?
     + program goes through terminal shapes, rendering until it gets to a terminal shape, or gets too small
  - Easy in the language?
     + drawing recursive shapes, repetition, patterns, small modifications
  - difficult?
     + conventional art, defined shapes, things with different, particular shapes
  - impossible?
     + do math, concurrency, conventional programs
     + Interesting - new version added loops, imperative structures
      - pushing the language farther along the spectrum
      - happens a lot with DSLs, goals change when users want more things

*Class tip - If Ben asks "Is X a DSL", the answer is probably yes*

Is Chess a DSL?
  - is it a PL?
     + Yes? Can specify it in terms of the chess notation
  - What does a program look like?
     + a program is a game - series of moves with thisencoding
  - what happens when a program runs?
     + two people play? is a person the computer?
     + replace things 1 by 1 with non-human components
       - instead of moving the pieces, give directions to a robot arm - tells it to move
       - Then, install a camera that looks at board state, makes decision for player
          + computation models human brain

Design/implementation tradeoff:
  - see graph on slides
  - high user ease -> direct interaction -> high implementer effort -> DSL

Evolution of DSLs
  - General purpose library - figure out what you want it to do
  - Add fluency with API - how do the words make sense together
  - remove things from host language - becomes internal DSL
  - Have more design goals - make the language external - add tools and environment
     + e.g. add different non-host syntax
  - Then users ask for features, add loops, conditionals, syntax, and it becomes general purpose again

Administration stuff (see slides)    


## How might we use today's class to help us with the project?

We can think about a DSL for a project using any of these definitions. Our DSL can be in this spectrum of gray area, as long as it has some intent to make a user's job in some particular domain easier. 

## How does it relate to...?

One of the main themes today was that things that start out as pure DSLs (e.g. Context Free) often get features added on as a result of people asking for more functionality. This can lead to lots of syntactic sugar and multiple ways to do things. In a lot of languages I've seen there's just too many different options for doing things to have a set standard, which can hurt code quality. 

## Materials

Notes sheet with discussion questions and terms for definitions. 