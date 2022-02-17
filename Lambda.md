Besides normal functions lambdas can be declared.
A lambda functions is created using the following syntax: 
```javascript
lambda [_captures..._] (_paramters..._) {
    // Some code here
}
```

The capture block [] be omitted if the lambda does not capture any variables.
Likewise () can be omitted if the lambda does not take paramters

All three are are valid lambdas.

```javascript
lambda (_paramters..._) {}
```

```javascript
lambda [_captures..._] {}
```

```javascript
lambda {}
```