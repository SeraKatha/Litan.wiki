Litan provides the possibility to write functions directly in its own assembly. This is mostly used for implementing functions in the standard library but is also available in user scripts. The assembly code is not checked by the compiler and is directly send to the ltna-assembler.

### Example
std::sqrt(a) from the standard library
```
asm sqrt(a) {
    "sqrt"
    "return"
}
```

| Instruction  | opcode | Description              | pops | pushs | args |
|-             | -      |-                         |-     |-      | -    |
| System       |        |                          |      |       |      |
|-             | -      |-                         |-     |-      | -    |
| exit         | 0x00   | Terminates program       |      |       |      |
| error        | 0x01   | Terminates program with error | |       |      |
| state        | 0x02   | Creates debug infos as string | |       |      |
| Binary ops   |        |                          |      |       |      |
|-             | -      |-                         |-     |-      | -    |
| add          | 0x10   | + two compatible values  | 2    | 1     |      |
| sub          | 0x11   | - two compatible values  | 2    | 1     |      |
| mlt          | 0x12   | * two compatible values  | 2    | 1     |      |
| div          | 0x13   | / two compatible values  | 2    | 1     |      |
| mod          | 0x14   | % two compatible values  | 2    | 1     |      |
| eql          | 0x15   | == two compatible values | 2    | 1     |      |
| ueql         | 0x16   | != two compatible values | 2    | 1     |      |
| sml          | 0x17   | < two compatible values  | 2    | 1     |      |
| bgr          | 0x18   | > two compatible values  | 2    | 1     |      |
| smleql       | 0x19   | <= two compatible values | 2    | 1     |      |
| bgreql       | 0x1a   | >= two compatible values | 2    | 1     |      |
| shift_l      | 0x1b   | left bit-shift           | 2    | 1     |      |
| shift_r      | 0x1c   | right bit-shift          | 2    | 1     |      |
| Unary ops    |        |                          |      |       |      |
|-             | -      |-                         |-     |-      | -    |
| neg          | 0x20   | negates value            | 1    | 1     |      |
