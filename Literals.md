In Litan you can use a number of different literals.

---

# Integers (64-bit signed)
`42` `1337` `0` `-1`

---

# Floats (64-bit IEEE-754)
`42.0` `4.6` `-1.5`

---

# Strings
`"Hello World"` `"Lorem impsum"`
##### Escape sequences
`\n` for newline  
`\t` for tab  
`\\` for \  
`\"` for "

--- 

# Arrays
`[1, 2, 3, 4, 5]` `[["Hello", "World"], 1, 2, foo]`
(foo is a previous declared variable)

---

# Lambdas
A lambda expression can be created like this
```
function(a, b...) {
    // some code 
}
```

Lambdas are considere literals and can be used like any other litaral.
The type created by lambdas is a function pointer

They can be returned
```
return function() {
    // code here
};
```

They can be assigned to variables
```
var foo = function() {
    // code here
};
```
The can be passed to functions
```
f(function() {
    // code here
});
```