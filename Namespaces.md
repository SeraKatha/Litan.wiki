### Declare a namespace

```C++
namespace <name> {
...
}
```

### Use a namespace
```C++
namespace::function
```

### Example
```C++
namespace foo {
    namespace bar {
        functions fx() {
            ...
        }
    }
    functions fx() {
        bar::fx();
    }
}

function main() {
    foo::fx();
    foo::bar::fx();
}

```

