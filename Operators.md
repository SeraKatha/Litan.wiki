# Binary operators + - * / % << >>
`a @ b` `a @= b`

Integral: Bool, Char or Int

| Operators       | a         | b        | result |
|-                |-          |-         |-       |
| + - * / % << >> | Integral  | Integral | Int    |
| + - * / %       | Integral  | Float    | Float  |
| + - * / %       | Float     | Integral | Float  |
| + - * / %       | Float     | Float    | Float  | 
| +               | String    | ?        | String |
| +               | Array     | ?        | Array  |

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