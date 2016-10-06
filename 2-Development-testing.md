# Simple example of test design

In the first part of the exercise, we will analyze and test a simple project that implements a cache. This cache implementation is abstract and is also generic (`AbstractCache<K,V>`), thus a derived class is needed with concrete generic type parameters for testing purposes. One of the main features of the cache is the time-to-live (TTL) counter. Each element gets a predefined number that indicates its time until the removal from the cache. When an element in the cache is accessed, then its TTL is reset to the initial, while all of the other elements will lose from their TTL value. For the first part of the exercise, we are going to use it with Integers through a simple derived class (`TestingCache extends AbstractCache<Integer,Integer>`). The cache has a restricted method (specially designed for public usage), which only allows a limited number of elements to put into the cache at once. The signature of the method is the following.

```Java
public boolean putAllRestricted(Map<? extends Integer, ? extends Integer> m)
```

The behaviour of the method is the following. Parameter `m` shall have at least 10 elements, or else it throws an exception indicating that the number of elements are below the minimum. If the number of elements in `m` is less than 100, then the elements are put into the cache, otherwise an exception is thrown showing that the number of elements is above the limit. The task is to define test cases to this method.

1. Based on the description of behavior, what are the most important cases that must be analyzed? Suggest test cases (inputs, expected outputs)!
2. What boundary values would be worth checking?

**CHECK: create a screenshot about a table you filled with the relevant cases.**

# Implementation and execution of tests

The implementation of the previously introduced `AbstractCache<K,V>` is the following.

![Outline of the class under test](images/junit/abstractcache-outline.png)

The task is to implement the test cases you specified previously. We are going to use [JUnit 4](http://junit.org/junit4/) to run the test cases.

See: [short introduction](http://www.vogella.de/articles/JUnit/article.html) to JUnit 4 if you are not already familiar with it.

The following project structure is available to work.

![Outline of the test project](images/junit/abstractcache-test-project.png)

* `src/test/java` folder is dedicated to the test files.
* `sut` folder contains the _system under test_ in a JAR file.

## Exercises
The project for these exercises can be found in workspace `lab2-1`.

1. Implement two of the previously designed test cases using an arbitrary type parameter in a new derived class.
2. The initialization phase of every test case is very similar. Migrate the same parts into a common method (`setUp`) by using the `@Before` annotation.
3. Most of the test cases still only differ in the inputs and the expected outcomes. It is unnecessary to create a method for each test cases. Instead, use parameterized tests (see e.g., [tutorial](http://www.ibm.com/developerworks/java/tutorials/j-junit4/section6.html)). Use parameterized tests for the remaining test cases you defined manually.
4. Since JUnit 4.11, it is possible to name each case when using parameterized test. Try out this feature (see [this discussion](http://www.ibm.com/developerworks/java/tutorials/j-junit4/section6.html) for help). Alternatively, you can use [JUnitParams](https://github.com/Pragmatists/JUnitParams), an open-source project that aims to alleviate the work with parameterized tests.
5. If the expected outcome is throwing an exception, then use the `@Test(expected = Exception.class)` annotation, where the `Exception.class` is the class of exception you expect.
6. The users are complaining about the slowness of method `delete`. Create a test case with an appropriate time limit that addresses this issue. Use the `@Test(timeout = <value>)` annotation for the test case.
7. Create a test suite, which involves all of the implemented test cases so far. See the `@SuiteClasses` annotation for details.

**CHECK: Create a screenshot of your final test code.**

# Measuring code coverage

One way to decide on the quality of a test suite is to measure the coverage it produces. Note that coverage may not indicate the real quality and bug-finding capability of a test suite, as it was already mentioned during the structure-based test design lecture. During this exercise, we are going to use [JaCoCo](http://www.eclemma.org/jacoco/) to measure the coverage of the previously created test cases.

Open the `lab2-2` workspace with the AbstractCache project. Copy your previously written test cases to the test skeleton of the one and only project located in this workspace. The project is already configured through Maven to produce HTML coverage reports, when running the compilation. Try to run the predefined Maven run configuration and check the produced coverage report (`target/site/jacoco/index.html`). Think about how can you improve your different coverage statistics, including the ones JaCoCo cannot measure (e.g., C/DC, MC/DC). Several commercial tools exist for various programming languages (e.g., [CTC++](http://www.verifysoft.com/en_ctcpp.html)), which are able to measure a wide range of coverage statistics.

**CHECK: create a screenshot about the generated HTML coverage report that shows the coverage your test cases achieved.**

# Testing in isolation

One of the most important tasks during unit testing is to ensure that the dependencies of the unit is replaced and it is executed in an isolated environment. Instead of manually creating controllable and observable stubs, we are going to use the [Mockito](http://mockito.org) framework to automatically generate them.

During the lecture, we learned that what kind of _test doubles_ are available. In this lab, we are going to use two of them that differ in the way the results of the tests are checked:
 * _stub_: used for checking the state or the return value of the SUT,
 * _mock_: used for checking the interaction between the SUT and its environment.

## Introduction to Mockito

_Mockito_ provides both stubs and mocks.

* Checking the state:

```Java
// create a test double (there is no separate stub() call)
List mockedList = mock(List.class);
// specify how the test double should respond to calls from the SUT
when( mockedList.get(0) ).thenReturn( "first" );
// call the SUT as in any test
String r = sut.queryList(mockedList, 0);
// assert the state or the return value of the SUT to decide the outcome of the test
assertEquals("first", r);
```

* Checking the interaction:

```Java
// create a test double, it automatically records all the calls received
List mockedList = mock(List.class);
sut.setList(mockedList);
// call the SUT as in any test
sut.add(0);
// verify the mock and not the SUT
// check that the SUT sent the required interactions
verify(mockedList).add(0);
```

In order to compile the previous snippets, one more line is required that imports the static methods of Mockito:

```import static org.mockito.Mockito.*;```

A crucial step when using Mockito is instantiating a _test double_ using the `mock` call (e.g., `List mockedList = mock(List.class)`). It is also possible to mock an interface or a concrete class. This will cause the followings:
 * all methods of `List` can be invoked on `mockedList`,
 * returns a basic value (e.g., null, 0, empty list) for all non-predefined invocation,
 * stores all invocations target to `mockedList`, thus they can be verified later.

In addition, the following features can be useful:
 * _Argument matcher_: if the mock is not expecting equality to a specific value.

`when(mockedList.get(`**`anyInt()`**`)).thenReturn("element");`

* _ArgumentCaptor_: checking the arguments passed to the mock.
* Checking a predefined number of invocations (`times(n)`,`atLeast(n)`,`atMost(n)`,`never()`):

`verify(mockedList,`**`times(2)`**`).add("twice");`

* Throwing an exception during a check.

`when(mockedList.get(-1)).thenThrow(new Exception());`

* `when` rules can override each other (the last one stays active).

Further descriptions can be found in the [documentation of Mockito](http://docs.mockito.googlecode.com/hg/latest/org/mockito/Mockito.html).

## Exercises

We have a skeleton that is modelling the behaviour of spaceships (`hu.bme.mit.spaceship` project found in workspace `lab2-3`). The task is to unit test the firing routine of a concrete spaceship of type `GT4500`. The definition is the following:

```Java
/**
* Tries to fire the torpedo stores of the ship.
*
* @param firingMode how many torpedo bays to fire
* SINGLE: fires only one of the bays.
* - For the first time the primary store is fired.
* - To give some cooling time to the torpedo stores,
torpedo stores are fired alternating.
* - But if the store next in line is empty the ship
tries to fire the other store.
* - If the fired store reports a failure, the ship
does not try to fire the other one.
* ALL: tries to fire both of the torpedo stores.
*
* @return whether at least one torpedo was fired successfully
*/
public boolean fireTorpedos(FiringMode firingMode)
```

The unit testing of class `GT4500` requires the isolation of external dependencies:
 * Identification of module dependencies.
 * Can all of the dependencies be influenced during testing? Is it easy to control the unit under test? If not, what are the possible solutions?
 * Create unit tests for method `fireTorpedos` based on the description of the module. For isolation, use the Mockito framework.
 * Try to think through, which one is more appropriate in the current situation: checking the state or checking the interaction? Use the most suitable approach when implementing the task.

**CHECK: create and annotate a screenshot about, which one you chose and where did you implement it.**

_**Note**_: The Spaceship project uses Maven to handle external libraries (such as JUnit, Mockito). Thus, when the class `GT4500` must be modified, the project shall be recompiled using Run As --> Maven Clean, then Run As --> Maven Install. When modifying the tests, this step can be omitted.

# Further reading

Holger Staudacher. "Effective Mockito Part 1", EclipseSource blog, 2011. URL: [http://eclipsesource.com/blogs/2011/09/19/effective-mockito-part-1/](http://eclipsesource.com/blogs/2011/09/19/effective-mockito-part-1/)