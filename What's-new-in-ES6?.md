# What's new in ES6?

## Constants
Support for constants (i.e "immutable variables").

```javascritpt
const PI = 3.141593;

console.log(PI);
```

## Scoping
Introduced Block-scoped variables using `let`

```javascript
var a = 10;

for (let i = 0; i < 10; i++) {
    let x = i + a;
    console.log(x, i, a);
}

console.log(x, i, a);
```