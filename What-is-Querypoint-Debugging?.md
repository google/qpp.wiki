Debugging tools reveal the internal state of programs.  Developers use these tools to understand why the output of a program fails to match their expectations for a given input. Querypoint debugging is a new way to reveal the internal state of programs.

Imagine debugging a program and finding a suspicious value in an object in the program's internal state. What previous operation in the program caused that value? A Querypoint debugger re-runs (possibly part of) the program and log the changes to the object, reporting (for example) the source location of the last change and the changed values. 

Querypoint debugging combines aspects of breakpoint and logging debugging. It's interactive like breakpoint debugging and it re-runs parts of the program like breakpoint debugging, but like logging you gather information from different source locations at different times. Let's look into this comparison in more detail.

## Comparison to Logging and Breakpoint Debugging

By far the two most successful debugging tools are logging (aka tracing) and breakpoint debugging. 

Logging records selected parts of internal state of a program as it runs. Logging is effective because it gives us a time-ordered summary of internal program state. An accurate and complete summary requires a lot of developer time: developers insert logging statements and recompile and re-run to see the results. Often we end up with too many to sort through easily or the log does not have the key information for a bug and new log statements must be added. 

Breakpoints halt execution, allowing the developer to explore all of the program internal state through a user-interface. Breakpoints provide generic output at a single execution point without coding, but developers spend a lot of time visiting different execution points and removing breakpoints they don't need.

Both logging and breakpoint debugging succeed because they are flexible -- the program can be run over and over with different inputs while debugging -- and scalable -- only suspicious parts of the program are affected by the debugging.  

All flexible and scalable debugging solutions require the developer to guess inputs that will trigger the bug and to guess parts of the program for initial exploration. Logging and breakpoint debugging gives the developer new information so they can guess again. For example, the developer may see a suspicious value in the log or breakpoint output, formulate a hypothesis about the source of the value, and add new logging or breakpoints to test the hypothesis. 

Querypoint debugging shares these critical properties. Querypoint debugging incorporates static and dynamic analysis behind the new information to accelerate the guessing game.  For example, the developer may ask for the 'last-change' of a suspicious value and the debugger provides a new view of the program's internal state at the point where that change is made.

Querypoint debugging uses the symbolic content of the source code. For example, 'last-change' is a query about an identifier value relative to position in the source code. Querypoints can be chained: after asking for the 'last-change' on a suspicious value, another 'last-change' can be requested from the results of the first query. 