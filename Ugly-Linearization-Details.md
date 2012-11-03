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

In general, whenever we encounter an compound expression in a value-producing position we replace it with a temporary and insert a `var` declaration for that temporary above the current statement. For example, `foo(a + b);` becomes
```javascript
var __qp_22 = a;
var __qp_27 = b;
var __qp_25 = __qp_22 + __qp_27;
var __qp_20 = foo(__qp_25);
```
When we encounter a compound expression in a value-consuming position (assignment) we replace it with a var declaration initialized with the compound expression (a LeftHandSideExpression).  For example, `b = a;` becomes
```javascript
var __qp_12 = b; 
var __qp_14 = b = a;
__qp_14;
```
We don't linearize the left-hand side at the assignment node, only its constituent expressions.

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
(temp=expr, expr=expr+1, temp)
```
 The expression `expr` must be a reference. A linear form is
```javascript
var __qp_11 = expr;
var __qp_13 = ++expr;
__qp_13; // trace write
__qp_11; // trace read
```
This is not the linearization of `expr = expr + 1`. 

Note that `expr` here is linear. Consider
```javascript
obj[foo()]++
```
where `foo()` can have side effects. We descend to the PostFixExpression and process `obj[foo()]`. We'll insert a declaration for the lookup expression:
```javascript
var __qp_9 = foo();
var __qp_11 = obj[__qp_9];
var __qp_13 = ++obj[__qp_9];
__qp_13;
__qp_11;
```
Thus we don't compute `foo()` twice when we expand the post fix operator.

Linearizing member access must bind the 'this' object if the member is a function and if the use is in a function call. For example, `obj.foo(5)` is not equivalent to:
```javascript
var __qp_9 = obj.foo;
var __qp_12 = 5;
var __qp_11 = __qp_9(__qp_12);
```
Instead we need 
```javascript
var __qp_9 = obj.foo.bind(obj);
var __qp_12 = 5;
var __qp_11 = __qp_9(__qp_12);
```


When the compound expression appears in a loop things get much more complicated.  For example,
```javascript
aLabel: for(var i = foo(); i < 54; i++) {}
```
 Here the temporaries have to be positioned correctly between the label and places in the loop. You can read the source for these ugly details.