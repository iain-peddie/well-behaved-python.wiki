# Overview

Recently, the way that user messages are sent to assertions were changed. On this page, I'm going to explain how they used to be specified, how they currently are, the benefits and disadvantages to the change, and finally, why the change was necessary.

## User messages

Occasionally, it is useful to add a little bit of extra context to a failed assertion message. I aim to have assertions fail so that just reading the assertion message, I know not only what test has failed, but why. This is hard in certain cases; usually, testing against true-like or false-like values does this. The message is usually something like 'Expected False to be True', which is not very helpful. 

Understanding what has gone wrong can be particularly hard if there is more than one code assertion in the tests. I don't feel that this necessarily violates the 'one assertion per test' guideline, because I view that guideline as being a logical assertion: something you could say in a long sentence or a short paragraph to a human. Often, these map to multiple assertions lines, especially when doing something like checking state on an object.

User messages can be used to add to the message that appears when an assertion fails, for example:

'before class should have been called: Expected False to be True'

## The old way

The old way was to add the user message as an optional extra in each of the assertion methods, for example:

~~~~~python
    expect(wasBeforeClassCalled).toBeTrue(userMessage = 'before class should have been called')
~~~~~

## The current way

The current way extracts the user message between the expect call and the actual assertion:

~~~~~ python
    expect(wasBeforeCalled).withUserMessage('before class should have been called').toBeTrue()
~~~~~
There are benefits and disadvantages of the current way of doing it. 

### Benefits of the new way

* Consistency. The way of specifying a user message will always now be the same. If anyone provides third party assertion objects, the user messages will still be specified in the same way. It also means that the messages should get formatted in the same way.
* Clarity. It is clear that the user message is just that: a message to users. Some methods only had one optional argument for the user message. The result of this is that some methods had extra arguments that were potentially confusing:

~~~~~ python
    expect(generateString()).toStartWith('asdf', 'lowercase')
~~~~~
* Consistency. The way of indicating a user message had to change for the case of expecitng method spies to have been called with specific arguments. As such, the old way and the new way were both in the library, but this made the calling syntax inconsistent.

### Disadvantages of the new way

* Fluent flow breaking. The user message specification breaks up the flow of the assertion. Without it, the fluent expectation looks as close as code can get to an English language sentence. The method specification breaks this, by adding a distracting clause in between

### Why the new way was necessary

The method spy expectation of being called with certain arguments became a thorny issue. If called the old way on a method with both optional arguments and optional keyword arguments, the userMessage argument would have to be placed between the positional arguments and the keyword arguments:

~~~~~ python
expect(spy).toHaveBeenCalledWith(1,2,3,4, userMessage='something', fifth=5, sixth=6)
~~~~~

Another problem is that the argument would been interpreted as a userMessage argument, instead of a parameter called userMessage going to the method spy. 

~~~~~ python
expect(spy).toHaveBeenCalledWith(userMessage='for spy')
"for spy: expected <spy> to have been called with () but it was called with (userMessage='for spy')"
~~~~~