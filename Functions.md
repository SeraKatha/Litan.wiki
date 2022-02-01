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
    std::println("Hello World");
}
```

```javascript
function main() {  
    var foo = 42;
    return foo * 10;
}
```

---

# Calls
`foo(42, "Hello World")` The function foo is called with the parameters `42` and `"Hello World"`

---

# Return
A Litan function can return a value with return statement.  
`return <expression>;`

If a function does not return anything, null is returned at the end of the function by default.

---

# Functions Pointers
To create a function pointer to a function the name of function needs to be prefixed with "&" and every parameter need to be replaced with the placeholder "_". A function pointer can be called with [[functional.ltn#ltninvokefx-params]]

### Example
`&foo(_,_,_)` creates a function pointer to the foo overload which takes 3 parameter.
