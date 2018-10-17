The goal of this lab is to try out tools that can generate tests from source or binary code (code-based or white-box test generators). 

These tools select relevant test inputs achieving high coverage or triggering exceptions. Moreover, they record the observed behavior and return values and encode them in assertions (in this way these test could be used in regression testing).

We will try out two tools working on Java bytecode:
 * [EvoSuite](http://www.evosuite.org/) uses search-based techniques (genetic algorithms),
 * [Randoop](https://randoop.github.io/randoop/) uses  feedback-directed random test generation.

## EvoSuite

**Read** the [short introduction](http://www.evosuite.org/evosuite/) about EvoSuite summarizing its main features.

EvoSuite can be used from the command line, from Maven, and it has a simple IntelliJ and Eclipse plugin. In this lab we will use the Maven plugin from the command line. 

