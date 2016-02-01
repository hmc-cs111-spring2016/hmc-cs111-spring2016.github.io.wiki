# Installing Scala

This page describes how to install Scala and several related tools that we'll use this semester. The steps are:

  1. [Make sure you have Java 8](#make-sure-you-have-java-8)
  1. [Install Scala](#installing-scala) (version 2.11.X)
  1. [Install sbt](#install-sbt) (a build tool) 
  1. *Optional*: [Install sbt-eclipse](#optional-install-sbt-eclipse) (a plugin to generate files for an IDE)
  1. *Optional*: [Install ScalaIDE](#optional-install-scalaide) (an Eclipse-based IDE)

_Note: All these tools are installed on the CS Lab machines and on the CIS laptop carts._

_Note: I compiled these instructions by installing the tools on my Mac, which runs Mavericks (OS X 10.9). If these instructions don't work for you, please edit the page to add instructions for your platform._

## Make sure you have Java 8
You probably already have Java installed on your system, but you may not have
Java 8. A quick (though not necessarily thorough) check is to run the following
command, in a terminal:
```
java -version

java version "1.8.0_05"
Java(TM) SE Runtime Environment (build 1.8.0_05-b13)
Java HotSpot(TM) 64-Bit Server VM (build 25.5-b02, mixed mode)
```
The text *`1.8`* is Java 8. If you don't have it, you should [download](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) 
and install it.

## Install Scala

### Easy version (on a Mac)
  1. Get [homebrew](http://brew.sh/). (Scroll down to the bottom of their page for installation instructions.)
  1. Run the following command at the terminal
```
brew install scala
```
### Harder version
  1. Download [Scala](http://www.scala-lang.org/download/)
  1. The download comes as a compressed archive; open the archive.
  1. *Optional*: Move the unpacked directory to a place where they won't be deleted (e.g., your home directory), and rename the folder to be `scala`.
  1. Test the installation from the command line:
```
pinter:~ ben$ ~/scala/bin/scala
Welcome to Scala version 2.11.7 (Java HotSpot(TM) 64-Bit Server VM, Java 1.8.0_05).
Type in expressions to have them evaluated.
Type :help for more information.

scala>
```
If it looks like this, you're all good.



## Install sbt
`sbt` stands for Scala Build Tool. It's an internal DSL for managing a project's dependencies, build configurations, etc. We'll occasionally use it in class. Follow the [instructions on sbt's webpage](http://www.scala-sbt.org/download.html) to install it.

If you run a Windows machine, you may be interested in these [Window specific instructions](http://www.scala-sbt.org/0.13/tutorial/Installing-sbt-on-Windows.html).

## *Optional*: Install sbt-eclipse
If you want to use an Eclipse-based IDE, then [sbt-eclipse](https://github.com/typesafehub/sbteclipse) is handy. Here's how to install it: create a file ` ~/.sbt/0.13/plugins/plugins.sbt` with the contents:
      ```
      addSbtPlugin("com.typesafe.sbteclipse" % "sbteclipse-plugin" % "4.0.0")
      ```

_Note: This is the filepath on a *nix system. If you're using windows, you'll 
   have to find the corresponding path._

_Note: You may have to add some of the directories (e.g., `plugins`) before
   you create the `plugins.sbt` file._

## *Optional*: Install ScalaIDE
The best way to install the IDE is to download a standalone version of Eclipse that's specialized for Scala.

 1. Download the appropriate file from http://scala-ide.org/download/sdk.html 
 2. Unzip the file
 3. Rename the unzipped folder from "eclipse" to "ScalaIDE"
 4. Move the ScalaIDE folder to Applications

_Note: Again, these instructions are for a Mac._

### Configure ScalaIDE
There are a few things you should do:

#### Add the Java 8 JRE to Eclipse
       1. Preferences → Java → Installed JREs → Add...
       2. Standard VM
       3. Provide the location of the Java 1.8 SDK. 
          * On a Mac, it's probably something like: /Library/Java/JavaVirtualMachines/jdk1.8.0_11.jdk/Contents/Home
       4. For the JRE name, use: Java 1.8

#### Add ScalaTest to the IDE
_Depending on your version of ScalaIDE, you may or may not need to add ScalaTest to the IDE._

  1. Go to Help → Install new software...
  1. Click the Add.. button (at the top right of the dialog)
  1. In the pop-up box, write "ScalaIDE" for `Name` and use the following URL for `Location`
```
http://download.scala-ide.org/sdk/lithium/e44/scala211/stable/site
```
  1. Click OK
  1. In the next box, expand the "Scala IDE plugins (incubation)" option, then check the box for "ScalaTest for Scala IDE"
  1. Click through all the mumbo-jumbo until you have to restart the IDE.

#### Increase the heap size
Follow [these instructions](http://wiki.eclipse.org/FAQ_How_do_I_increase_the_heap_size_available_to_Eclipse%3F) to increase the heap size.

#### Set the Eclipse encoding to UTF-8. 
      1. In the Preferences pane, select General → Workspaces
      2. Set "Text file encoding" to "Other:" "UTF-8"


## For archlinux
_By Adam Dunlap (Fall 2015)_

This is approximately how I got scala to work on the command line

 1. Install sbt, scala, jdk8-openjdk, and vim-scala-git (vim-scala-git is an AUR package but isn't required)
 1. Fork and clone the github repo
 1. Navigate to the directory with `build.sbt` (in this assignment, that's the `labs` directory)
 1. Run `sbt`
 1. In the sbt command prompt, run something like `testOnly org.scalalabs.basic.lab01.HelloWorldExerciseTest`

Some other notes:
 * For me, intalling jdk8-openjdk left the `java` binary as java 7 (the java binary is provided by java-runtime-common and is just a symlink to the java provided by jre7-openjdk). I put another symlink earlier in my PATH that pointed to java8's java. I'm not sure if this is necessary because things appear to work when I later removed it but if java 8 problems appear this may be the cause