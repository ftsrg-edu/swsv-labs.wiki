# Simple example of test design
In the first part of the exercise, we will analyze and test a simple project that implements a cache. This cache implementation is abstract and is also generic (`AbstractCache<K,V>`), thus a derived class is needed with concrete generic type parameters for testing purposes. For the first part of the exercise, we are going to use it with Integers through a simple derived class (`TestingCache extends AbstractCache<Integer,Integer>`). The cache has a restricted method (for public usage), which only allows a limited number of elements to put into the cache at once. The signature of the method is the following.

`public boolean putAllRestricted(Map<? extends Integer, ? extends Integer> m)`

The behaviour of the method is the following. Parameter **m** shall have at least 10 elements, or else it throws an exception indicating that the number of elements are below the minimum. If the number of elements in **m** is less than 100, then the elements are put into the cache, otherwise an exception is thrown showing that the number of elements is above the limit. The task is to define test cases to this method.

1. Based on the description of behavior, what are the most important cases that must be analyzed? Suggest test cases (inputs, expected outputs)!
2. What boundary values would be worth checking?

**CHECK: create a screenshot about a table you filled with the relevant cases.**

# Implementation and execution of tests


# Testing in isolation
One of the most important tasks during unit testing is to ensure that the dependencies of the unit is replaced and it is executed in an isolated environment. Instead of manually creating controllable and observable stubs, we are going to use the [Mockito](http://mockito.org) framework to automatically generate them.

During the lecture, we learned that what kind of _test doubles_ are available. In this lab, we are going to use two of them that differ in the way the results of the tests are checked:
 * _stub_: used for checking the state or the return value of the SUT,
 * _mock_: used for checking the interaction between the SUT and its environment.

## Introduction to Mockito

_Mockito_ provides both stubs and mocks.

* Checking the state:
```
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
```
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

**CHECK: create a screenshot about the features you tried out from the previous descriptions.**

## Exercises

We have a skeleton that is modelling the behaviour of spaceships (`C:\code\EX3\Spaceship` workspace, `hu.bme.mit.spaceship` project). The task is to unit test the firing routine of a concrete spaceship of type `GT4500`. The definition is the following:

```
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

**CHECK: create a screenshot on the written answers for these questions.**
 * Create unit tests for method `fireTorpedos` based on the description of the module. For isolation, use the Mockito framework.

**CHECK: create a screenshot on the implemented tests including the mocks.**
 * Try to think through, which one is more appropriate in the current situation: checking the state or checking the interaction? Use the most suitable approach when implementing the task.

**CHECK: create and annotate a screenshot about, which one you chose and where did you implement it.**

_**Note**_: The Spaceship project uses Maven to handle external libraries (such as JUnit, Mockito). Thus, when the class `GT4500` must be modified, the project shall be recompiled using Run As --> Maven Clean, then Run As --> Maven Install. When modifying the tests, this step can be omitted.

# Further reading
Holger Staudacher. "Effective Mockito Part 1", EclipseSource blog, 2011. URL: [http://eclipsesource.com/blogs/2011/09/19/effective-mockito-part-1/](http://eclipsesource.com/blogs/2011/09/19/effective-mockito-part-1/)