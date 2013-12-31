# How behaviour modifiers work alone

There are four behaviour modifiers:
* andReturn(value). This causes the method spy to return the given value when the method being spied on is called, rather than None, which is the default
* andRaise(ExceptionClass). This causes the method spy to raise an exception of the given class when the method being spied on is called
* andCallThrough(). This causes the method being spied on to be called when the spy is called
* andCall(callableThing). This causes the given callable object to be called when the method spy is called.

# Behaviour modifiers can be stacked

Each modifier is a method on MethodSpy which returns self. This means that they can, in principle, be chained together. So you could have a line like:

~~~~~ python
spyOn(obj.method).andCallThrough().andReturn(5)
~~~~~~

# How modifiers stack

In the unlikely event that you find yourself needing to use more than one behaviour modifier, here are how the behaviours combine:

## andCall with andCallThrough is equivalent to andCall

The method spy keeps around the original method for when it needs to call through. andCallThrough() sets a flag to call through. andCall() replaces the method, and sets the call through flag. As such, the two combine which is equivalent to andCall being the equivalent behaviour.

## Return values

The priority is this:
* If an exception is raised, there is no return value from the spy
* If andReturn() is called, the value set is what is returned
* Otherwise, if andCall or and callThrough is called, the return value of the function being called out to is the return value from the spy.
* Otherwise, None is returned

The reason for this is that if you want to call the original method or any other, and you want a set return value, the action most consistent with both requests is to call the method, and then set the return value. However, using andCall(foo).andReturn(bar) is a bit silly. You could get the same result by having foo always return bar.

## Exceptions

The priority is this:
* If calling out, and an exception is raised in the external method, that exception bubbles through the call to the method spy.
* Otherwise, if andRaise() is called, that exception is raised
* Otherwise no exception should be raised

If andCall() or andCallThorugh() is called, that method is called first, with no exception handling in the method spy; the spy should look just like the original method in that case, with a bit of bookeeping so that it is possible to detect if the method has been called.

The design decision here is how is best to combine the semantics of 'I want <x> to be called' with 'I want <Y> to be raised', while not modifying the beahvior of <x>. The best way seems to be call x directly, don't catch any exceptions from <x>, and then raise <Y>. This does mean that if <x> raises and exception, the spy will not get an opportunity to raise <Y>.

## andRaise() beats andReturn()

This is consistent with standard behaviour. An exception being thrown starts unwinding the call stack, and the return value is never returned.

