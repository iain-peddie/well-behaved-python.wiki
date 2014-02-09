If you're using emacs to develop your code, the most convenient way of running tests is to run using compile mode. 

At the moment, there is no way of running the package as an application, so you need to write your own script that defines your test suite, and then runs it. I'm currently planning to work on this once I've finished work on the spy/fake subpackage.

Using makefiles
---------------

If you're happy using makefiles, you can add a default rule to run all your tests like:

~~~~~ make
run_tests: 
     python3 myTestSuite.py --verbose
~~~~~

Then M-x compile from a directory will do what you want. I personally find I do this so often, that it well worth binding compile and recompile to quicker keys.

Running directly
----------------
Alternatively, you could type the python command directly as the argument. But if you're doing this a lot, you could instead customise the compile-command variable. You should do this via customize.

Running
-------
When this runs, it prints out the stack trace. Compile mode already knows how handle python stack traces, so you can iterate through errors using the standard compile-mode combination C-x ` (or whatever you have rebound it to...)

Font-locking pass/failed/ignore to green/red/orange
---------------------------------------------------

In order to make pass/fail/ignores go green/red/orange, the source for compile.el needs to be tweaked a little. This is because we only want to font-lock the messages, we don't want them treated as errors. Otherwise you'd have to scroll through every test before you can get to the first error stack trace. 

The best way I found was to edit compile.el's font lock mode to add rules to font lock passing, failing and ignored tests. There is a patch to do this to compile.el for emacs 24.3.1 in src/emacs/comile.el.diff.

Then you can have a verbose mode console output which outputs in colour.

