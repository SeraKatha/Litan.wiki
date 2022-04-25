# Switch and Choose
since 2.1  

Litan provides two different switch constructs

## Switch-Statement

The switch statement is the commonly known switch/case-statement used by many languages.

```javascript
switch(<expression>) {
   case <static_expression>: <statement>;
   ...
   ..
   .
   default: <statement> // default case is optional
}
```

### Example

```javascript
var y = 3;
switch(y) {
    case 1: std::println(41);
    case 3: std::println(1337);
    default: throw "Error";
};
```

## Choose-Expression

The choose expression the is the same as a switch but as an expression.  
If the default case is missing null will be returned if no case matches.  

### Syntax 

```javascript
choose(<expression>) {
   case <static_expression>: <expression>; // The ";" is optional
   ...
   ..
   .
   default: <expression> // default case is optional
}
```

### Example

```javascript
var y = 3;
var x = choose(y) {
    case 1: 42;
    case 3: 1337;
    default: null;
};
```