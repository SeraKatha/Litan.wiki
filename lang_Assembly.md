until 2.0  

Litan provides the possibility to write functions directly in its own assembly. This is mostly used for implementing functions in the standard library but is also available in user scripts. The assembly code is not checked by the compiler and is directly send to the ltna-assembler.

### Example
std::sqrt(a) from the standard library
```
asm sqrt(a) {
    "sqrt"
    "return"
}
```
f : Float64  
i : Int64  
u : Uin64  
n : Nulltype  
fx : FunctionPointer  
bo : Bool  
by : Byte  
arr : Array  
str : String  

| Instruction  | opcode | Description              | pops | pushs | args |
|-             | -      |-                         |-     |-      | -    |
| | | | | | |
| System       |        |                          |      |       |      |
| exit         | 0x00   | Terminates program       |      |       |      |
| error        | 0x01   | Terminates program with error | |       |      |
| state        | 0x02   | Creates debug infos as string | |       |      |
| | | | | | |
| Binary ops   |        |                          |      |       |      |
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
| | | | | | |
| Unary ops    |        |                          |      |       |      |
| neg          | 0x20   | negates value            | 1    | 1     |      |
| not          | 0x21   | negates value logically  | 1    | 1     |      |
| inc          | 0x22   | Increments Int or Float  | 1    | 1     |      |
| dec          | 0x22   | Decrements Int or Float  | 1    | 1     |      |
| | | | | | |
| Values       |        |                          |      |       |      |
| newi         | 0x30   | pushes Int onto stack    |      | i     | i    |
| newf         | 0x31   | pushes Float onto stack  |      | f     | f    |
| newu         | 0x32   | pushes Raw 64 bits onto stack | | n     | u    |
| true         | 0x33   | pushes Bool(true) onto stack |  | bo    |      |
| false        | 0x34   | pushes Bool(false) onto stack | | bo    |      |
| null         | 0x35   | pushes null onto stack   |       | n    |      |
| elem         | 0x36   | push_back to array       | arr, 1 | arr |      |
| char         | 0x37   | append String + 1 char   | str    | str | 1by  |
| char_4       | 0x38   | append String + 4 char   | str    | str | 4by  |
| char_8       | 0x39   | append String + 8 char   | str    | str | 8by  |

### Algorithms (algorithm)
The algorithm instruction binds Litan functions to C++ algorithms 
| code | Litan stdlib usage   | c++ |
| -    | -                    | - |
| 0x00 | std::sort_ascn(...)  | std::sort(...) descending |
| 0x01 | std::sort_desc(...)  | std::sort(...) ascending  |
| 0x02 | std::is_sorted_ascn  | std::is_sorted |
| 0x03 | std::is_sorted_desc  | std::is_sorted |
| 0x10 | std::find(...)       | std::find_if(...) behaves like std::find |
| 0x20 | std::copy_front(...) | std::copy(...)
| 0x20 | std::copy_back(...)  | std::copy(...)
| 0x30 | std::fill(...)       | std::fill(...)
| 0x40 | std::reverse(...)    | std::reverse(...)