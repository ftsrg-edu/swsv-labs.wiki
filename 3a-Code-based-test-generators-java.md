The goal of this lab is to try out tools that can generate tests from source or binary code (code-based or white-box test generators). 

These tools select relevant test inputs achieving high coverage or triggering exceptions. Moreover, they record the observed behavior and return values and encode them in assertions (in this way these test could be used in regression testing).

We will try out two tools working on Java bytecode:
 * [EvoSuite](http://www.evosuite.org/) uses search-based techniques (genetic algorithms),
 * [Randoop](https://randoop.github.io/randoop/) uses  feedback-directed random test generation.

## EvoSuite

**Read** the [short introduction](http://www.evosuite.org/evosuite/) about EvoSuite summarizing its main features.

EvoSuite can be used from the command line, from Maven, and it has a simple IntelliJ and Eclipse plugin. In this lab we will use the Maven plugin from the command line. 

(The rest of this section is based on the [EvoSuite Maven tutorial](http://www.evosuite.org/documentation/tutorial-part-2/), but it adds some other exercises.)

 * Download and unzip the [tutorial project](http://www.evosuite.org/documentation/tutorial-part-2/):
```
  wget http://evosuite.org/files/tutorial/Tutorial_Maven.zip
  unzip Tutorial_Maven.zip
  cd Tutorial_Maven
```

 * EvoSuite works on Java bytecode, thus compile it first:
```
  mvn compile
``` 

 * Look at the existing `pom.xml`.

 * Add EvoSuite to the `pom.xml` as a plugin to the Maven build to be able to call its tasks:
```xml
  <build>
    <plugins>
      <plugin>
        <groupId>org.evosuite.plugins</groupId>
        <artifactId>evosuite-maven-plugin</artifactId>
        <version>1.0.6</version>
      </plugin>
    </plugins>
  </build>
```

* See what goals the plugin offers:
```
  mvn evosuite:help
```

 * 