# List of useful pages

## Beyond the tutorial

### [Creating and using custom expectations](https://github.com/iain-peddie/well-behaved-python/wiki/Creating-and-using-custom-expectations)

This explains how to create a custom expectations class and use it in the standard syntax of expect(myType).myExpectationMethod()

## Design decisions

This section contains pages which explain the motivation behind several choices that have been made, and hopefully will makes some decisions and changes more clear

### [Changes to the way user messages are specified](https://github.com/iain-peddie/well-behaved-python/wiki/Changes-to-the-way-user-messages-are-specified) 

This page explains why the way custom extra parts of assertion messages was changed

### [How behavior modifiers for MethodSpy combine](https://github.com/iain-peddie/well-behaved-python/wiki/How-behavior-modifiers-for-MethodSpy-combine)

This page explains how the MethodSpy behavior modifiers andReturn(), andRaise(), andCallThrough() and andCall() combine, with a little explanation as to why the effects of combining them are as they are.

### Miscellaneous topics

### [Running within emacs] (https://github.com/iain-peddie/well-behaved-python/wiki/Running-within-Emacs)

This page explains how to run a unit test session within emacs with error location using compile mode, and how to enhance compile mode to print test results in red, orange and green for failing, ignored and passing tests.