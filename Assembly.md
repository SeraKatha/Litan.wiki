Litan provides the possibility to write functions directly in its own assembly. This is mostly used for implementing functions in the standard library but is also available in user scripts. The assembly code is not checked by the compiler and is directly inlined and send to the ltna-assembler.

### Example
ltn::sqrt(a) from the standard library
```
asm sqrt(a) {
    "sqrt"
    "return"
}
```

| instructions | description | pops | pushs |
|-             |-            |-      |-     |
| add          | Adds two compatible types | 2 | 1 |