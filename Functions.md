# Function
A Litan function can be declared with one of the following ways.

Statemement block a body  
```javascript
function name(param1, ...) {  
    // Some code here  
}
```

Single expression as a body    
```javascript
function name(param1, ...) => // Expression goes here  
```

The function main() without parameters is the starting point of a Litan program.  

### Examples
```javascript
function hello() {  
    return "Hello World";
}
```

```javascript
function main() {  
    std::println("Hello World");
}
```

```javascript
function add(a, b) {
    return a + b;
}
```

```javascript
function add(a, b) => a + b
```

---

# Calls
`foo(42, "Hello World")` The function foo is called with the parameters `42` and `"Hello World"`

---

# Return
A Litan function can return a value with return statement.  
`return <expression>;`

If a function does not return anything, null is returned at the end of the function by default.