#Junit and Unit tests-   
**Antoine Bour / Nov 16***

###   [1. Why](#chapter-1)        
###   [2. Unit Lifecycle](#chapter-2)
###   [3. How](#chapter-3)
#####   [a. Principles](#chapter-3a)
#####   [b. One Mocking Framework: Mockito](#chapter-3b)
#####   [c. Exemple:](#chapter-3c)
#####   [d. Most used commands:](#chapter-3d)
#####   [e. In a Unit Test:](#chapter-3e)

___
###<a id="chapter-1">   [1. Why](#chapter-1)       </a> ###

Different kinds of test approach exists (refer to waterfall vs Agile test pyramid)

-	Units tests
    -	Is the application tested and deployable?
    -	Test individually each functions/method.
-	Integration tests
    -	Is the application integrated with its execution environment
    -	Test the result of function A interactions with function B.
-	Acceptation tests
    -	Is the application accepted by the end user?

We are interested here by the Units tests.
For more info: Refer to Code Quality documentation

###<a id="chapter-2">   [2. Unit Lifecycle](#chapter-2)</a>###

Junit follows a specific sequence of events when invoking tests.
-	It constructs a new instance of the test case for each test method
    -	If 5 tests method: 5 instances: No shared instances are allowed between test method.
-	For each test Method, call of setUp() Method (or @Before)
-	Calls the test method
-	Calls the tearDown() method (or @After)

###<a id="chapter-3">   [3. How](#chapter-3)</a>###
#####<a id="chapter-3a">   [a. Principles](#chapter-3a)</a>#####

-	Respect code conventions	
-	Easy and lisible
-	Test only one comportment
-	Call to dependances are to be limited
    -	 Easy and lisible.
	-    Test only one comportment
	-    Call to dependences are to be limited
	-    Use mocks (object that simulate a real object -Db, webservice –).

-    A test case is composed of 3 objects:
    -	A Start context
    -	A prediction 
    -	An End context

-	Tests cases are based on [assertions](http://junit.org/junit4/javadoc/latest/org/junit/Assert.html "")
-	[TestSuite](http://junit.sourceforge.net/junit3.8.1/javadoc/junit/framework/TestSuite.html "") can be defined, they allow to regroup multiple test and indicate the execution order


#####<a id="chapter-3b">   [b. One Mocking Framework: Mockito](#chapter-3b)</a>#####

-	Test a component that depends on other component but which is not yet developed 
-	Unit test! We only test 1 class!
-	Infrastructures’ concerns that make impossible the testing
-	Real component are slow
-	Our test has to be the smallest possible. Why testing another linked class that may contain bug?

A Mock simulates the comportment from the classes used by the method/function that has to be tested.

Mockito allows:
-	Mocking
-	Spying objects
-	Simulate/chec comportment
-	Simplify Unit Testing
-	[Behavior Driven Development (TDD)](http://site.mockito.org/mockito/docs/2.1.0-RC.1/org/mockito/BDDMockito.html "")

<table>
<tr>
<td>Mock object</td>
<td>
Dummy implementation for a class or interface in which is defined the output of a certain method call<br>
They can be created manually or through framework.
ClassName mockClass = Mockito.mock(ClassName.class)
Mockito can be used through Junit
</td>
</tr>
<tr>
<td>Stubbing</td>
<td>
Controll class comportment and returned values.
when mock.method()).thenReturn(..)
We add a comportment to a method/function
	
Exemple: 
```java
stub(categoryService.getAllCategory()).toReturn(new ArrayList<Category>());
```
</td>
</tr>
<tr>
<td>thenCallRealMethod</td>
<td>Call real method. Do not Stub it.</td>
</tr>
<tr>
<td>@Spy</td>
<td>Mock that wrap an object. An instance of implemented class. Using Spy, the real method is called.
</td>
</tr>
</table>

#####<a id="chapter-3c">   [c. Exemple:](#chapter-3c)</a>#####
-	Refer to project learningMockito:
    -	[https://github.com/LearningRbcRegistry/Unit-Testing.git](https://github.com/LearningRbcRegistry/Unit-Testing.git "")
    -    [https://github.com/LearningRbcRegistry/Unit-test-Mockito.git](https://github.com/LearningRbcRegistry/Unit-test-Mockito.git "")	


#####<a id="chapter-3d">   [d. Most used commands:](#chapter-3d)</a>#####

<table>
<tr>
<td>@Mock</td>
<td>Shorthand for mock creation</td>
</tr>
<tr>
<td><a href="https://static.javadoc.io/org.mockito/mockito-core/1.10.19/org/mockito/InOrder.html">inOrder</a>.verify</td>
<td>Verify the call order of functions/methods inside the tested function/class
<br>Example: Project Mockito2, AuthenticatorApplicationTest.testAuthenticate
</td>
</tr>
<tr>
<td>verifyZeroInteractions</td>
<td>Make sure that there is no interactions between mocks</td>
</tr>
<tr>
<td><a href="https://static.javadoc.io/org.mockito/mockito-core/2.2.21/org/mockito/Mockito.html#stubbing_consecutive_calls">Stubbing consecutive calls</a></td>
<td>
when(mock.someMethod("some arg"))
   .thenThrow(new RuntimeException())
   .thenReturn("foo");

On first call it will return a RuntTimeException, 
On second call it will return “foo”
<br>
Example: Project Mockito2, AuthenticatorApplicationTest.testAuthenticate, check Boolean actual/actual2
</td>
</tr>
<tr>
<td><a href="https://monkeyisland.pl/2009/01/13/subclass-and-override-vs-partial-mocking-vs-refactoring/">PartialMock</a></td>
<td>Call the real method on specific mock method call</td>
</tr>
<tr>
<td>Verify</td>
<td>Check that certain behavior happened the wished number of times. (Example Mockito2)</td>
</tr>
<tr>
<td>verifyNoMoreInteraction</td>
<td>Checks if any of given mocks has an unverified interaction</td>
</tr>
<tr>
<td>verifyZeroInteractions</td>
<td>Verifies that no interactions happened on given mocks</td>
</tr>
<tr>
<td>doThrow()</td>
<td>Stubbing a void method with an exception</td>
</tr>
<tr>
<td>doAnswer()</td>
<td>Stub the void method with a generic Answer</td>
</tr>
<tr>
<td>doReturn()</td>
<td>Same than when()</td>
</tr>
<tr>
<td>doNothing()</td>
<td>Ask Mokito to go in the method but without testing their content</td>
</tr>
</table>

#####<a id="chapter-3e">   [e. In a Unit Test:](#chapter-3e)</a>#####

-	Create Objects
-	Create Mock objects
-	Stubbing
-	Calls the test method
-	Make assumptions
    -	Asserts
    -	Verify (exact 0/n call of wished method  in the test)
    -	Check call order inside tested function
    -	Timeout

[...]

-	Mockito with Rest: / RestAssured: This is part of integration Tests.
-	Selenium:	http://docs.seleniumhq.org/


