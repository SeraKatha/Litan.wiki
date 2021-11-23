# Functions
A Litan function can be declared in the following form.

```javascript
function name(param1, ...) {  
    // Some code here  
}
```

The function main() without parameters is the starting point of a Litan program

### Examples
```javascript
function main() {  
    return "Hello World";
}
```

```javascript
function main() {  
    var foo = 42;
    return foo * 10;
}
```

# Calls
A function is called with call operator `->`

`->foo(42, "Hello World")` The function foo is called with the parameters `42` and `"Hello World"`