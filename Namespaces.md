### Declare a namespace

```C++
namespace <name> {
...
}
```

### Use a namespace
```C++
<name>::<function>
```

### Example
```C++
namespace foo {
    namespace bar {
        functions fx() {
            ...
        }
    }
}

function main() {
    return foo::bar::fx();
}

```

