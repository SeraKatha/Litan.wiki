Besides normal functions lambdas can be declared.

### Syntax

A lambda functions is created using the following syntax: 
```javascript
lambda [_captures..._] (_paramters..._) {
    // Some code here
}
```

### Optional [] and ()

The capture block [] be omitted if the lambda does not capture any variables.
Likewise () can be omitted if the lambda does not take paramters

All 4 are are valid lambdas.

```javascript
lambda [] () {}
```

```javascript
lambda () {}
```

```javascript
lambda [] {}
```

```javascript
lambda {}
```