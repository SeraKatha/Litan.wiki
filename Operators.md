# Binary operators + - * / % << >> < > <= => == != && ||
`a @ b`  
`a @= b`  

### Operator +
`a + b`  
`a += b`  
Addition, String concatenation, Array concatenation  

### Operator -
`a - b`  
`a -= b`  
Subtraction  

### Operator *
`a * b`  
`a *= b`  
Multiplication  

### Operator /
`a / b`  
`a /= b`  
Division  

### Operator %
`a % b`  
`a %= b`  
Modulo  

### Operator <<
`a << b`  
`a <<= b` (since 1.1)  
Bitshift  

### Operator >>
`a >> b`  
`a >>= b` (since 1.1)  
Bitshift  

### Operators < 
`a < b`   
Smaller  

### Operators <= 
`a <= b`   
Smaller or equal  

### Operators >
`a > b`   
Bigger  

### Operators >= 
`a >= b`   
Bigger or equal  

### Operators ==
`a == b`   
Equal  

### Operators != 
`a != b`   
Unequal  

### Operators && 
`a && b`   
Logical and  

### Operators || 
`a || b`   
Logical or  

### Conversion and type table

| Operators         | a         | b        | Result |
|-                  |-          |-         |-       |
| << >>             | Int       | Int      | Int    | 
| + - * / %         | Integral  | Integral | Int    | 
| + - * / %         | Integral  | Float    | Float  |
| + - * / %         | Float     | Integral | Float  |
| + - * / %         | Float     | Float    | Float  | 
| +                 | String    | Any      | String |
| +                 | Array     | Any      | Array  |
| +                 | Array     | String   | Array  |
| +                 | Any       | String   | String |
| +                 | Any       | Array    | Array  |
| < > <= => == !=   | Any       | Any      | Bool   | 
| && ||             | Any       | Any      | Bool   |

Integral: Bool, Char or Int

---

# Unary operators - !
`@a`

### Operator -
`-a`  
Arithmetic Negation  

### Operator !
`!a`
Logical not

### Conversion and type table

| Operators | a         | Result |
|-          |-          |-       |
| -         | Integral  | Int    | 
| -         | Float     | Float  | 
| !         | Any       | bool   | 

Integral: Bool, Char or Int

