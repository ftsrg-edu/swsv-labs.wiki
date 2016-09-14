Author: [Dávid Honfi](https://github.com/davidhonfi)

### 1. Introduction

In this exercise, students will get familiar with Microsoft IntelliTest (formerly known as Microsoft Pex), a state-of-the-art code-based test generator tool. IntelliTest is able to automatically generate test inputs for source code written in C#. In the background, IntelliTest uses the symbolic execution technique, which attempts deriving inputs that are able to execute, thus covering reachable parts of the source code.

IntelliTest uses Parameterized Unit Tests (PUTs), which are test methods extended with parameters. This idea was also introduced in the Developer Testing with JUnit exercise of this course. PUTs can be filled with the commonly used testing statements (Arrange/Act/Assert). By using IntelliTest, there is no need for defining inputs for the PUTs, because the tool generates them during a so-called Exploration phase (this is where symbolic execution is applied).

IntelliTest is currently available only in the Enterprise version of Visual Studio 2015. Thus, during this exercise, this IDE will be used.

### 2. Simple test generation

#### 2.1 Tutorial

In this part of the exercise, the basic functions of IntelliTest are introduced through very simple code samples.

**The solution to be used can be found in the following folder: ```c:\code\EX5\SWSV.Simple\SWSV.Simple.sln```. Open this solution in Visual Studio.**

IntelliTest is able to generate inputs by simply right-clicking on a method without having parameterized test methods (in the background, the tool creates temporary files). In the class ```Simple```, **right click on the method ```IfBranching``` and select Run IntelliTest**. This triggers the execution and opens a new tool window in the bottom as seen in the figure below.

![IntelliTest UI in Visual Studio](images/intellitest/intellitest-ui.png)

Figure 1: The user interface of IntelliTest.

The tool exposes several information regarding the test generation process and its results. In the second row of the window (starting with a green tick), the aggregated results can be found. The number next to the tick indicates the number of tests finished without errors, while the number next to the cross means the number of failing tests. Right after this, a coverage indicator is placed, which measures the overall block coverage (see [this thread](http://stackoverflow.com/a/4966843/4849526) for explanation) of the generated test cases.

Below, there is a table containing the details of the generated test cases and the generated test code on the right hand side.
 * The `target` column denotes the construction of the unit under test. In the current example, the class `Simple` was instantiated with its default constructor.
 * The next column (`condition`) contains the values to be assigned for the only input parameter (in this case 11 and 0).
 * The `result(target)` column contains the object state of the unit under test after the execution with the given input values. In this scenario, it did not changed (since the class `Simple` does not have any properties or fields to modify).
 * The `result` column contains the return value of the method method under test in the given test case.
 * The `Summary/Exception` column denotes the occurence of Exceptions during the execution of the test case (if there is any).

The selected test cases can be persisted for further usage by clicking on the save icon in the top row of the IntelliTest window.

#### 2.2 Exercises

Try to answer the following questions for the methods `SwitchBranching`, `ForLoop` and `SwitchAndFor`.

1. What input values shall be chosen for testing?
2. Run IntelliTest. What kind of inputs were generated? Do they match the expectations?
3. Get an overview of the generated test code. What type of assertions are they containing?
4. Save the generated test cases and right-click on the saved test cases and select Run Tests.
5. Select Test in the Visual Studio menu bar and choose Analyze Code Coverage -> All Tests. What is the coverage achieved of the test suite?

### 3. Advanced test generation

**Open the ```c:\code\EX5\SWSV.Complex\SWSV.Complex.sln``` solution.** The solution contains a project, which has three classes: `Service`, `ServiceManager` and `ServiceConsumer`. In this exercise, the scenario is that the `ServiceConsumer` consumes a `Service` that can be only obtained using the `ServiceManager`.

1. The unit under test is the ServiceConsumer class and its one and only method `ConsumeService`.
2. Create a PUT method for `ConsumeService` by right-clicking on the method and selecting Create IntelliTest. This will show a window which asks for details for the new test project. In the current exercise, the default values are acceptable, thus just accept them.
3. Try running IntelliTest on the PUT. What is your expectations? What are the results?
4. Click on the yellow warning sign found in the top bar of the IntelliTest window. The warning message states the following: `could not guess how to create SWSV.Complex.ServiceManager`
5. This indicates that IntelliTest could not create an instance of `ServiceManager`. Take a look at the `ServiceManager` class and try to guess what could be the problem.
6. These kind of issues can be resolved using factory methods, which guide IntelliTest on how to create an instance of a class in a desired state. Right-click on the warning message mentioned before and select Fix. This will generate a new `Factories` folder in the Test project and a new file called `ServiceManagerFactory`. This static class has a method, which is annotated with a `PexFactoryMethod` attribute that denotes the type of the factory. The method, by default, throws an exception. Delete this statement and add a statement that is able to create and return an instance of `ServiceManager` by using the appropriate method (property).
7. Run IntelliTest again. What improvements can be noticed? What problem can be noticed? Try to guess the cause.

The class `ServiceManager` has another method called `ReplaceService`. In the next part of the exercise, this is the unit under test.

1. Create a PUT for the `ReplaceService` method. The new PUT shall be placed in the previously created Test project, thus when the test project settings window pops up, select the existing project.
2. Run IntelliTest on the newly created PUT. What are the experiences?
3. In the current exercise, an assumption is made to this method, which is the following: the caller of the `ReplaceService` method never passes null as an argument (e.g., it is by specification, or guaranteed by an API). IntelliTest supports these kind of assumptions with the `PexAssume.XXX` static methods. If these methods are called in the PUT before the unit under test, the tool will generate inputs in respect of these assumptions. Try to create two assumptions that guides IntelliTest to generate only non-null values for the `newService` parameter and its `Name` property too.
4. IntelliTest also supports assertions in the PUT. By specification, when the `ReplaceService` is called, the stored `Service` instance in the `ServiceManager` is only replaced when the names of `Service`s do not match. Thus, the tests shall verify this too. Create two assertions using the `PexAssert.XXX` methods in an if-else construct that verify the equality of the new and the old `Service` instances. (Hint: store the `target.Service` in a local variable before calling the method under test.)
5. Run IntelliTest on the PUT and try to get an overview about what happened.

Now, there is a PUT that is able to verify the implementation based on the specification too. When, in the future, the implementation changes somehow (but the specification does not), IntelliTest only has to be re-executed to regenerate tests and to verify the functionality.

### 4. Visualizing test generation

The previous parts of the exercise ignored the background functionality of IntelliTest. Taking a little bit deeper look into IntelliTest may help understanding the workflow of symbolic execution-based test generation. Thus, in the final part of this exercise, visualization of symbolic execution is applied for that purpose.

A symbolic execution of a program can be represented in a so-called symbolic execution tree. The nodes are representing places in the source code, while directed edges are drawn when a symbolic execution path is executed through the connected nodes. The visual representation also contains several additional information regarding the nodes and the execution.

1. **Open the ```c:\code\EX5\SWSV.Simple\SWSV.Simple.sln``` solution again**, which was used in the tutorial.
2. Create PUTs (and a test project) for the four methods found in class `Simple` by right-clicking on the class name and selecting Create IntelliTest.
3. Add ``c:\code\ref\SEViz.Monitoring.dll`` as reference to the previously created test project by right-clicking on the References in the test project tree and selecting Add Reference.
4. Add the `[SEViz]` attribute on top of the `[PexMethod]` attribute for the method `IfBranchingTest` (Visual Studio will require to add the `using SEViz.Monitoring` statement to the top of the file).
5. Run IntelliTest on method `IfBranchingTest`. When the execution finishes, a popup will appear that indicates new SEViz graph availability. Select yes for loading.
6. In the opening window, the symbolic execution tree starting from the method `IfBranching` is being visualized interactively.
 * Shape, color and border of each node represent different information snippets.
    * Shape: Indicates whether a call to a constraint solver was made in that point of the execution.
    * Border: Indicates whether the node has source code place information attached.
    * Color: Leaf nodes are colored to indicate whether the corresponding execution path has a generated test case (red or green depending on its result [red: erroneous test case execution, green: error-free test case execution ]) or not (orange).
 * Hovering a node will present its path condition (in incremental form), name of the containing method and the source code mapping (if it is available).
 * Clicking on a node (selecting) will show its detailed metadata including every essential information with detailed descriptions in the Properties window of Visual Studio.
 * Double-clicking on a source-mapped node will jump to and select the corresponding source code line in the editor.
 * Selecting source lines, then right-clicking and selecting "Show Selected Lines in SEViz" will select the corresponding nodes in the symbolic execution tree.
7. Try out the features on the other three methods too by attributing them with `SEViz` and answer the following questions.
 * Why does every execution contains the `target != null` condition? (Hint: think of the unit under test as the target)
 * How are the path conditions built up in a branching?
 * Which branch is executed first in a branching? (Hint: look at the node identifiers and use the source mapping)
 * When do orange nodes appear? (Hint: Use the `ForLoop` method)