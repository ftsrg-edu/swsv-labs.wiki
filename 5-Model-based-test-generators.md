The goal of this lab is to try out model-based testing (MBT) and a model-based test generator tool.

In the lab we will use the open-source [GraphWalker](http://graphwalker.github.io) tool. (There are many more MBT tools, see e.g. [this overview](http://mit.bme.hu/~micskeiz/pages/mbt.html).)


## Overview of GraphWalker

GraphWalker in a nutshell: GraphWalker

 - uses an _Extended Finite State Machine (EFSM)_ model for test design,
 - can _generate paths_ from the graph model using different algorithms and coverage criteria, and
 - uses Java code for the adaptation layer to connect the model to the implementation to support test execution.

### Modeling

 - Models are stored in the _GraphML_ format and can be created in the [yED](http://www.yworks.com/en/products_yed_about.html) model editor. (The model can be created using Java code, but it is not recommended.)
 - The model is a combination of a **Usage and System model** (according to the terminology used in the lecture). The SUT is modeled from a testing point of view:
  - Edges represent the **input events** coming from the users or the environment of the SUT. Input events do not have parameters.
  - Output actions of the SUT are not modeled, but the nodes of the model represent the **states**, where the SUT should move after the given input events.
 - The model can contain **variables** that can be initialized in nodes and manipulated in actions on edges. The variables are to be used in **guards** on edges.
 - GraphWalker can work with several models to create hiearchical models using the SHARED keyword in nodes.
 - Many GraphWalker examples use the `v_` prefix for nodes (vertex) and `e_` for edges, but it is not mandatory.

**Paths** generated from the model are the test sequences:
 - edges represent receiving inputs and performing some action in the SUT, and
 - nodes represent performing some validation that the SUT indeed behaved as expected and responded and/or moved to the expected state.

The recommendation of the authors of GraphWalker is to try to model first with simple FSMs, and use only EFSMs (variables) when necessery, as  

SEE: [GraphWalker modeling syntax](http://graphwalker.github.io/yed_model_syntax/)

### Test generation

GraphWalker supports the following **generators**:
 - random walk,
 - A* (shortest path to a specific vertex or edge),
 - quick random.  

GraphWalker supports the following **stopping conditions**:
 - edge or vertex coverage [%],
 - requirement coverage [%],
 - reach a specific edge or vertex,
 - time duration.

Tests can be generated **offline** or **online**:
 - offline: GraphWalker only prints the generated paths. These can be used to validate the model or store them to execute later in some way.
 - online: GraphWalker is connected to the SUT and executes each step on the SUT before generating the next step. Test adaptation code is required to map events in the model to the actual implementation.

SEE: [Generators and stop conditions](http://graphwalker.github.io/generators_and_stop_conditions/)

### Test adaptation

An adaptation layer is required to concretize the abstract model elements and map them to the elements of the implementation.

GraphWalker can use Java code for adaptation. From the adaptation code any test execution framework or tool can be called (e.g. simple Java code if the SUT is a Java library, [Selenium](http://www.seleniumhq.org/) if the SUT is a web application, [Sikuli](http://www.sikuli.org/) if the SUT is a desktop application, or [Appium](http://appium.io/) if the SUT is a mobile app).

The structure of the adaptation code is the following:
 - GraphWalker generates an **interface** from the model, where for each node and edge there is a method without parameters.
 - Tests should **implement** this interface and call the SUT in the methods for edges, and verify the SUT's response or state using asserts in the methods for nodes.

### Usage of GraphWalker

GraphWalker is quite flexible and can be used and configured in several ways.

#### Command line interface (CLI)

GraphWalker binary (graphwalker-cli-X.Y.Z.jar ) needs to be downloaded from the project's website, and called from the command line.

The location of the model, the generator and stopping condition to use can be specified as parameters.

SEE: [CLI - overview and global options](http://graphwalker.github.io/cli-overview/)

#### Maven

GraphWalker can be used directly in a Maven build just by adding GraphWalker as a dependency in the pom.xml.

The models should be placed inside the `src/main/resources` folder in a folder structure similar to the application' package hierarchy.

There are several goals for GraphWalker, e.g.:
 - `graphwalker:generate-sources`: generates the interface from the model. The interface is placed inside the `target/generated-sources/graphwalker/` folder.
 - `graphwalker:test`: will call GraphWalker for all tests annotated with the `@GraphWalker` annotation.

 The generator and stopping conditions can be specified as parameters in the `@GraphWalker` annotation. In this case no `@Test` methods are needed.

 An other option is to specify generators and stopping conditions imperatively in Java code in `@Test` methods. In this case the usual `test` goal should be called instead of `graphwalker:test`.

SEE: [GraphWalker Maven - test](http://graphwalker.github.io/maven-test/)

## Exercises

### Simple tutorial

The GraphWalker website contains a good tutorial to get to know the above concepts:

[Introduction to using GraphWalker](http://graphwalker.github.io/introduction/)

**Go through** the above tutorial, and
 - open the model in yED and understand the purpose of the model and how the _rememberMe_ variable is used,
 - generate a test sequence offline,
 - create the test code for the model,
 - run tests using GraphWalker.

Note: The tutorial does not use any real implementation, just println-s to simulate calling the SUT.

**CHECK**: create a screenshot the output of the `runFunctionalTest` test.

### Simple exercise

In this exercise we will create the model from a specification, and write the adaptation code interacting with a Java implementation.
