# Binary +
`a + b` `a += b`

Integral: Bool, Char or Int

|a|b|result|
|-|-|-|
| Integral | Integral | Int |
| Integral | Float | Float |
| Float | Integral | Float |
| Float | Float | Float | 
| String | ? | String |
| Array | ? | Array |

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