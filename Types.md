# Primitives
### int
64-bit signed integer in 2's complement format.

### float 
64-bit IEEE-754 double-precision floating point value.

### bool
Simple boolean value with at least 1 bit.

### char
8-Bit character

--- 
# Objects

### String
### Array
Array holding values of mixed types.

### IStream
Input Stream reading from an input source 

### OStream
Output stream writing to an output target

---

# Type Promotion

bool < char < int < float

All primitive operands are promoted to the "highest" necessary Type before any operation. In arithmetic operations boolean and char values are cast to at least int with true = 1 and false = 0 and to the UTF-8 code for chars.