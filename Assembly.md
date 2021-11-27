Litan provides the possibility to write functions directly in its own assembly. This is mostly used for implementing functions in the standard library but is also available in user scripts. The assembly code is not checked by the compiler and is directly inlined and send to the ltna-assembler.

### Example
ltn::sqrt(a) from the standard library
```
asm sqrt(a) {
    "sqrt"
    "return"
}
```

| instructions | Description              | pops | pushs |
|-             |-                         |-     |-      |
| add          | + two compatible values  | 2    | 1     |
| sub          | - two compatible values  | 2    | 1     |
| mlt          | * two compatible values  | 2    | 1     |
| div          | / two compatible values  | 2    | 1     |
| mod          | % two compatible values  | 2    | 1     |
| eql          | == two compatible values | 2    | 1     |
| ueql         | != two compatible values | 2    | 1     |
| sml          | < two compatible values  | 2    | 1     |
| bgr          | > two compatible values  | 2    | 1     |
| smleql       | <= two compatible values | 2    | 1     |
| bgreql       | >= two compatible values | 2    | 1     |
| shift_l      | left bit-shift           | 2    | 1     |
| shift_r      | right bit-shift          | 2    | 1     |