**Overview**

NUnit is a unit-testing framework for all .Net languages. And has a similar flavor as powerful unit testing frameworks in other languages. It supports test automation, sharing setup and shutdown code for tests, aggregating tests into collections, and independence of the tests from the reporting framework.

To achieve this, Nunit test supports some important concepts in an object-oriented way.

**Test fixture**

This is the attribute that marks a class that contains tests and, optionally, setup or teardown methods. A test fixture represents the preparation needed to perform one or more tests, and any associated cleanup actions. This includes an abstract base class, so the well-known Abstract Fixture pattern may be implemented if desired.

**Test case**

A test case is the individual unit of testing. It checks for a specific response to a particular set of inputs. TestCaseAttribute serves the dual purpose of marking a method with parameters as a test method and providing inline data when invoking that method. 

**Test suite**

A test suite is a collection of test cases, test suites, or both. The Suite Attribute defines subsets of tests to be run from the command line, using the /fixture option.

**Test runner**

The nunit.exe program is a graphical runner. It shows the tests in an explorer-like browser window and provides a visual indication of the success or failure of the tests. It allows you to run single tests or suites selectively and reloads automatically as you modify and re-compile our code.

**Creating the Test Project**

The NUnit test module provides a rich set of tools for constructing and running tests.  

![unit test3](https://user-images.githubusercontent.com/100336874/164040267-34965203-86e5-4615-aa3c-b0be3d543367.png)


**Usage**

1. The NUnit Framework caters to a range of attributes that are used during unit tests.

2. Each module is tested independently to ensure that the objective is met.

**Creating the First Test**

![unit test](https://user-images.githubusercontent.com/100336874/164037925-78fcd7d0-91ab-4b54-b3cd-57cd2fdca9f9.png)

**Adding more features**

![unit test2](https://user-images.githubusercontent.com/100336874/164039863-6f499769-a26b-4570-92b8-19bbfc6001eb.png)
