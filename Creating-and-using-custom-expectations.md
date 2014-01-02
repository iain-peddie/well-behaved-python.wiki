It is occasionally useful to create your own custom expectations object, especially if working with class heirarchies, or with code that frequently uses types which are not yet covered by WellBehavedPython.

Here, we explain how this can be achieved by following through an example

# The example

We will consider the case of a sample project that is doing a lot of complex analysis, and wants some extra logic for expecting things of complex numbers.

## Create a class which derives from WellBehavedPython.BaseExpect

The class you create should then have one method for each type of expectation you need.

First, create a class deriving from BaseExpect:

~~~~~ python
from WellBehavedPython.BaseExpect import BaseExpect

class ComplexNumberExpectations(BaseExpect):

    def __init__(self, actual, strategy, reverseExpecter = None):
        BaseExpect.__init__(self, actual, strategy, reverseExpecter)

~~~~

## Write your first expectation method

Next, implement the expectation methods. Each method should then configure a message for use if the expectation fails. This would usually be done by calling BaseExpect.buildMessage.

~~~~~ python
class ComplexNumberExpectations(BaseExpect):
    # ...
    def toHaveAMagnitudeGreaterThan(self, expected):
        baseMessage = "to have a magnitude greater than {}".format(expected)
        message = self.buildMessage(baseMessage, None)
        # ...

~~~~

The error messages would then look like:
~~~~~
"Expected (1+2j) to have a magnitude greater than 5"
"Expected (5+7j) not to have a magnitude greater than 3"
~~~~~

Next, perform the comparison. If it fails, call self.fail(message); otherwise, call self.success(message).
Both calls are needed for both positive and negative expectations to work. 

~~~~~ python3
class ComplexNumberExpectations(BaseExpect):
    # ...
    def toHaveAMagnitudeGreaterThan(self, expected):
        # ...
        if abs(self.actual) > expected:
             self.pass(message)
        else:
             self.fail(message)
~~~~~

## Write the remaining expectation methods

Repeat the avove, for all the remaning expectation methods that are needed. 

## Register this expectation class

We want ComplexNumberExpectations to  be used when a Complex number is being expected against. To do this we need to provide two items:

* A function or lambda expression which takes the atual values and returns True if actual is a Complex, and False otherwise
* A function which matches the BaseExpect constructor signature and creates an instance of ComplexNumberExpectations. 

The first is relatively simple lambda expression. The CommplexNumberExpectations will do for the latter. (If we had created a class with more arguments, we would need to have wrapped this up with a factory method, or lambda expression.)

Then all we need to do is the registration

~~~~~ python
from WellBehavedPython.api import registerExpectationsClass
from ExampleModule import ComplexNumberExpectations

registerExpectationsClass(lambda actual: isinstance(actual, complex), 
                          ComplexNumberExpectations)
~~~~~

