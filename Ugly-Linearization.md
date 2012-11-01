These are notes on the qpp algorithm internals, maybe only for me ;-)

Internally qpp uses 'linearization', a syntax tree transformation that converts complex expressions to statements with simple expressions containing tracing code (which of course makes them more complex than the inputs ;-).

For an input like
```
x = foo();
```
The result we want looks like this:
```javascript
var __qp_153 = foo();
var __qp_147 = x = ((__qp_activation._153 = window.__qp.trace(__qp_153)), __qp_153);
((__qp_activation._147 = window.__qp.trace(__qp_147)), __qp_147);
```
We introduced two local temporary variables named by the character offset of the original expression. The parenthetical funky expression,
```javascript
((__qp_activation._153 = window.__qp.trace(__qp_153)), __qp_153);
```
means "log the value of the temp __qp_153, then be the temp value". If we elide the tracing then the result we want is:
```javascript
var __qp_153 = foo();
var __qp_147 = x = __qp_153; 
__qp_147;
```
The last statement here ensures that the assignment statements value is available the same way before and after the transformation.

In general, whenever we encounter an compound expression we replace it with a temporary and insert a `var` declaration for that temporary above the current statement.  

Some operators are themselves compound expressions: ++, += and friends. These need to be expanded then linearized. For example,
```javascript
++expr
```
becomes
```javascript
expr = expr + 1;
```
then `expr` will be linearized on each side of the assignment to trace the value before and after the write.
Similarly the binary assignment operators need pre-expansion. 

Postfix is harder:
```javascript
expr++
```
becomes
```javascript
(temp=a, a=a+1, temp)
```
so the linear form is
```javascript
var __qp_11 = a;
var __qp_13 = a = __qp_11 + 1;
__qp_11;
```
This is not the linearization of `a = a + 1`.

When the compound expression appears in a loop things get much more complicated.  For example,
```javascript
aLabel: for(var i = foo(); i < 54; i++) {}
```
 Here the temporaries have to be positioned correctly between the label and places in the loop. You can read the source for these ugly details.