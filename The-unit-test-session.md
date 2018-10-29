# The unit test session

### Proposal

A working session to cover a live example of implementing unit tests for an application.

#### The basics

Some key concepts before we start

* Unit tests are totally decoupled from external variables/data/systems
* Focus on the Test Pyramid

	![Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid/testPyramid.png)
	
* Use dependency injection whenever possible
* Make dependency injection usage always possible
* Test coverages matters, but is not everything
* The three A's:
	* Arrange
	* Act
	* Assert

#### The beginning

The session will start with a simple console application that is incomplete. It has some methods implemented and others throwing exceptions. We will implement tests for these methods. Some examples of tests we will implement:

* Success tests: make sure the methods do what they are supposed to do
* Negative tests: check if the validations in the methods are working
* Exception checking: check for exceptions we can catch from the methods

#### Adding more complexity

Now we will add some IO to the application. This will be added using an interface that holds some basic operations. This will enable us to test our application mocking this interface. We will also implement this interface and test this implementation. Some of the tests we will work on:

* Tests with mocking: validation of our application behavior when using the IO interface
* Integrated tests of the IO component of our application


### Additional reading
https://martinfowler.com/articles/practical-test-pyramid.html