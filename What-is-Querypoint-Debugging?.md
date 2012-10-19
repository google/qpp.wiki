Imagine debugging a program and finding an object property with a suspicious value in the program's internal state. What previous operation in the program caused that value? A Querypoint debugger re-runs an event in the program and log the changes to the object, reporting (for example) the source location of the last change and the changed values. 

Debugging tools reveal the internal state of programs.  Developers use these tools to understand why the output of a program fails to match their expectations for a given input. Querypoint debugging is a new way to reveal the internal state of programs invented by [Salman Mirghasemi](https://github.com/google/qpp/wiki/Salman-Mirghasemi's-Work-on-Querypoint-Debugging) during his PhD work at EPFL [citation].

Querypoint debugging combines aspects of breakpoint and logging debugging. It's interactive like breakpoint debugging and it re-runs parts of the program like breakpoint debugging, but like logging it gathers information from different source locations at different times. 

Querypoint debugging differs from any combination of breakpoint and logging by leveraging compiler technology and program state information to selectively trace the program. Thus the developer provides the intuition by picking object properties with suspicious values and the debugger provides the analysis to track the properties through the execution.  The combination gives Querypoint debugging more focus than either conventional method, leading higher developer efficiency. 

The similarities between conventional debugging and Querypoint debugging mean developers will be able to transition quickly; the differences mean they will gain value from the new method quickly.

## Logging and Breakpoint Debugging

By far the two most successful debugging tools are logging (aka tracing) and breakpoint debugging. Let's consider how they work and why they are successful. 

Logging records selected parts of internal state of a program as it runs. Logging is effective because it gives us a time-ordered summary of internal program state. However, an accurate and complete summary requires a lot of developer time: developers insert logging statements and recompile and re-run to see the results. Often we end up with too many to sort through easily or the log does not have the key information for a bug and new log statements must be added. 

Breakpoints halt execution, allowing the developer to explore all of the program internal state through a user-interface. Breakpoints provide generic output at a single execution point without coding, but developers spend a lot of time visiting different execution points and removing breakpoints they don't need.

Both logging and breakpoint debugging succeed because they are flexible -- the program can be run over and over with different inputs while debugging -- and scalable -- only suspicious parts of the program are affected by the debugging.  

All flexible and scalable debugging solutions require the developer to guess inputs that will trigger the bug and to guess parts of the program for initial exploration. Logging and breakpoint debugging gives the developer new information so they can guess again. For example, the developer may see a suspicious value in the log or breakpoint output, formulate a hypothesis about the source of the value, and add new logging or breakpoints to test the hypothesis. This is the cycle of debugging as we know it.

## Querypoint debugging compared to Logging/Breakpoint debugging.

Querypoint debugging shares the critical properties of flexibility and scalability. The program does not need to run in a special environment; only the parts of the program implicitly selected by the developer have extra debugging overheads or cause tracing output. 

Querypoint debugging logs values from the running program but organizes these values first by source code identifiers like a breakpoint debugger and second by time. Thus the developer need not filter and correlate log messages, the debugger does that work.

Querypoint debugging accelerates the cycle of debugging. Querypoint debugging incorporates static and dynamic analysis behind the new information to accelerate the hypothesis verification cycles.  For example, the developer may ask for the 'last-change' of an object property with a suspicious value and the debugger provides a new view of the program's internal state at the point where that change is made.  

Querypoints can be chained: after asking for the 'last-change' on a suspicious property, another 'last-change' can be requested from the results of the first query. Here we begin to see how Querypoint debugging can open a new avenue for debugging. Beyond accelerating the debugging cycle, we can use the symbolic analysis across multiple debugging cycles to help developers review the hypotheses they have already explored. 

The problem with breakpoint debugging is that you can only observe things at a single point in time. Logging lets easily compare values across time, but requires tons of typing. Querypoint debugging is the best of both worlds.