### ltn::invoke(fx, params)
Takes a callable function pointer and an array of parameters.
"ltn::invoke" calls the function and forwards the return value of the call.

##### Example
```c++
ltn::invoke(&foo(_,_,_), [1,2,3])
```