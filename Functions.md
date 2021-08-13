### In General
A Litan function can be declared as follows. 
```
function <Name> (<ParamType> <ParamName>, ...) -> <ReturnType> {
    // something happens right here :)
} 
```

### Examples
```
function say(String message) -> Void {
    ->ltn::println(message);
    return; // optional
}
```

```
function add(Int a, Int b) -> Int {
    return a + b;
}
```