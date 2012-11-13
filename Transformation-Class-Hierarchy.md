<pre>


              InsertingTransformer                   insert statements in same block
               ^  ^  ^  ^
               |  |  |  +
               |  |  |  FunctionPreambleTransformer  forwarding pointers
               |  |  +
               |  |  LinearizeTransformer            compound expressions to statements
               |  +
               |  PropertyChangeQuery                lastChange
               |
               ExpressionTracingTransformer          recording expressions


                                                        +</pre>