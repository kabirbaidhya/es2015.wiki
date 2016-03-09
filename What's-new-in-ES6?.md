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

## Arrow Syntax

Introduce short hand syntax for closures with `=>`

```javascript
odds  = evens.map(v => v + 1);
pairs = evens.map(v => ({ even: v, odd: v + 1 }));
nums  = evens.map((v, i) => v + i);

// ES6 way
setTimeout(() => console.log('Hello from the ES6'), 1000);

// ES5 way
setTimeout(function() {
     console.log('Hello from the ES5');
}, 1000);
```

# Default parameters

Simple and intuitive default values for function parameters.

```javascript
function f (x, y = 7, z = 42) {
    return x + y + z
}

console.log(f(1));
console.log(f(1, 1));
console.log(f(1, 1, 1));
```

# String Interpolation

Introduced expression interpolation and multi-line strings. 

```javascript
var customer = { name: "Foo" }
var card = { amount: 7, product: "Bar", unitprice: 42 }
var message = `Hello ${customer.name},
want to buy ${card.amount} ${card.product} for
a total of ${card.amount * card.unitprice} bucks?`;

// The ES5 way
var message5 = "Hello " + customer.name + ",\n" +
"want to buy " + card.amount + " " + card.product + " for\n" +
"a total of " + (card.amount * card.unitprice) + " bucks?";
```

# Destructuring Assignment

We can destructure arrays into variables like this: 
```javascript
var list = [ 1, 2, 3 ];
var [ a, , b ] = list;
[ b, a ] = [ a, b ];

// Old ES5 way
var list = [ 1, 2, 3 ];
var a = list[0], b = list[2];
var tmp = a; a = b; b = tmp;
```

Similarly, we can destructure objects like this: 
```javascript
var { op, lhs, rhs } = getASTNode();

// Old ES5 way
var tmp = getASTNode();
var op  = tmp.op;
var lhs = tmp.lhs;
var rhs = tmp.rhs;
```


# ES6 Classes

More OOP-style and boilerplate-free classes.

```javascript
class Shape {
    constructor (x, y) {
        this.move(x, y)
    }
    move (x, y) {
        this.x = x
        this.y = y
    }
}

var s = new Shape(1, 2);
console.log(s);

// Old ES5 way
var Shape = function (x, y) {
    this.move(x, y);
};
Shape.prototype.move = function (x, y) {
    this.x = x;
    this.y = y;
};
```

## Others
There still are lots of other important features, check these links for full information: 
* https://github.com/lukehoban/es6features
* http://es6-features.org/
* https://babeljs.io/docs/learn-es2015/