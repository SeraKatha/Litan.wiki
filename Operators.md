# Binary +
`a + b`  

### a and b are both numeric types
An arithmetic addition is performed.
Type promotion may be applied.

### At least one operand is an array
An array concatenation is performed.
The possible non-array operand is converted into a single element array.

### At least one operand is a string
A string concatenation is performed.
The possible non-string operand is converted into a string.

### Incompatible types
The addition of incompatible types throws an exception.

---

# Binary - * / %
`a - b` `a * b` `a / b` `a % b`  
### a and b are both numeric types
Corresponding arithmetic operation is performed.
Type promotion may be applied.

### Incompatible types
The addition of incompatible types throws an exception.

---

# Binary <<
`a << b`  
TODO

---

# Binary >>
`a >> b`  
TODO

---

# Unary -
`-a`  
Negates an numeric type (Bool, Int, Float).
Bools are promoted to Ints.

---

# Unary !
`!a`  
Logical not operator.
Non-Bool types are evaluated for truthiness before performing the not operation. 