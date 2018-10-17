The goal of this lab is to try out tools that can generate tests from source or binary code (code-based or white-box test generators). 

These tools select relevant test inputs achieving high coverage or triggering exceptions. Moreover, they record the observed behavior and return values and encode them in assertions (in this way these test could be used in regression testing).

We will try out two tools working on Java bytecode:
 * [EvoSuite](http://www.evosuite.org/) uses search-based techniques (genetic algorithms),
 * [Randoop](https://randoop.github.io/randoop/) uses  feedback-directed random test generation.

**WARNING**: These tools will call the methods in the classes under test with random parameters. Be careful and do not run these tools on code that writes/deletes files, as during test generation it could delete your data!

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

 * See the source code of the project. It has four classes for simple data structures.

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

 * The generate goal can be used to start test generation. See its parameters:
```
  mvn evosuite:help -Ddetail=true -Dgoal=generate
```

 * EvoSuite runs its genetic algorithm and searches for new tests until a time limit is reached (`timeInMinutesPerClass`). By default this time limit is 2 minutes, but we will first try to generate tests with a bit lower time limit:
```
  mvn evosuite:generate -DtimeInMinutesPerClass=1
```

 * Observe the output of `generate` (starting a new job for each class).

 * Print the high-level information for the generated tests:
```
  mvn evosuite:info
```

 * We can see that the generated tests reached quite high code coverage. 
 * The generated tests are located in the hidden folder `.evosuite` right now. That folder contains logs and the generated tests (in the `best-tests` folder) among other. Currently these tests cannot be executed, thus let's export them to the `src/test/java` folder (note: EvoSuite can keep the generated tests separated from the manual tests, see the original tutorial on how to do this if you are interested):
```
  mvn evosuite:export
``` 
 * Seethe generated tests. Every test has two files. The one ending in `ESTest_scaffolding.java` helps to run the tests in a sandbox (this is important if the code under test uses file system or network calls). The one ending in `ESTest.java` contains the generated tests in JUnit format.
 * Investigate `Stack_ESTest.java`. 
   * What kind of test were generated? 
   * What do these tests do?
   * What do the tests with exceptions do? 
   * Are there any errors in the classes under test?

 * Run the tests in the usual way:
```
 mvn test
```

 * Inject and error into the code of the Stack class. Run the tests again. Are the tests able to detect the fault?

**CHECK**: Create a screenshot about the output of the tests.

## Randoop

 * **Read** the [introduction](https://randoop.github.io/randoop/manual/index.html#Introduction) and [stages of test generaiton](https://randoop.github.io/randoop/manual/index.html#generation_stages) sections of Randoop's manual to get a quick overview about the tool.

 * Download the latest version from the (releases)[https://github.com/randoop/randoop/releases]. As of now it is `randoop-all-4.1.0.jar`.

 * Set an environment variable pointing to the downloaded jar file. On Linux adjust the following command to point to the correct location:
```
  export RANDOOP_JAR=/home/.../randoop-all-4.1.0.jar
```

 * Run the following command to print the help message for generating tests:
```
  java -cp $RANDOOP_JAR randoop.main.Main help
```

 * Generate tests for the Stack class from EvoSuite tutorial. Randoop needs the compiled class files, and you need to set the Java [class path](https://docs.oracle.com/javase/8/docs/technotes/tools/windows/classpath.html) correctly, otherwise Randoop will not found it.
 * Navigate to the `target\classes` folder of `Tutorial_Maven`. The `Stack.class` is located inside the folder `tutorial`, and its fully qualified name is `tutorial.Stack`. 
 * Call Randoop to generate tests for Stack:
   * In `-cp` the `.` means that Java should also search for classes in the current directory. The `:` character is the separator in the class path. Note that the testclass is given with its fully qualified name, and the `.class` extension is not needed.
```
  java -cp .:$RANDOOP_JAR randoop.main.Main gentests --testclass=tutorial.Stack
```

* **NOTE**: On Windows you can use the following commands:
   * Pay attention that in Windows the `;` character is the separator in the class path.
   * If you encounter the error "Cannot find the Java compiler. Check that classpath includes tools.jar", see [this](https://randoop.github.io/randoop/manual/index.html#cannot-find-main). 
```
  set RANDOOP_JAR="C:\code\randoop-all-4.1.0.jar"
  java -cp .;%RANDOOP_JAR% randoop.main.Main gentests --testclass=tutorial.Stack
```

  