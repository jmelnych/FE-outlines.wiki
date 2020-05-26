# Differences in ES5, ES6, ES7, ES8
## Stages

0. Stage 0 - Strawman (ideas)
1. Stage 1 - Proposal (detailed description)
2. Stage 2 - Draft (description of syntax and semantic)
3. Stage 3 - Candidate (testing and evaluation)
4. Stage 4 - Finish (ready to be included in standart)

## Declarations: tricky things
if redefining for let is ok, `let name = "Bob"; name = "Joe";`
and not ok for const,
consider arrays: they can be modified:
``` 
const name = ["Bob", "Joe"];
name.push("Danny");
```
and the same goes with objects, that `const` but modifiable.

``` 
const person = {
    name: "Bob",
    age: 24
};
person.name = "Danny"; //valid
```

Good rule of thumb:
Use const whenever possible. If you need to change you variable,
come back and change it to let.

## Scope
With var, it will be ok:
``` 
if (true) {
    var a = 1;
}
a // 1
```
Consider this with let or const:
```
if (true) {
    let a = 1;
}
a // error, a is not defined, becase is not visible here
```




## Functions

### ES5
``` 
function (x) {
    return x * x;
}
```
### ES6
``` 
const square = (x) => x * x;
```

### This
Context of `this` is different.

## Function prototypes
!Note
Arrow functions do not have prototype.
``` 
function Person() {}
Person.prototype.hi = function(){};
```

Contrary, in arrow function it will lead to error:

``` 
const Person = () => {};
new Person(); //error -> Person is not a constructor
``` 
Functions in more details
[here](https://dmitripavlutin.com/6-ways-to-declare-javascript-functions/).
## Classes
ES5
``` 
function Animal(age) {
    this.age = age;
}
```

ES6
``` 
class Animal {
    constructor(age) {
        this.age = age;
    }
}
```

## Methods
ES5
``` 
const point = {
    x: 10,
    y: 5,
    draw: function() {...}
};
```

ES6
``` 
const point = {
    draw() {...} // laconic syntax
};
```

## Objects
### Merging objects in ES5 with Object.assign():
Assume we need to merge two object into a new one:
``` 
const obj = {a: 1, b: 2};
const obj2 = {c: 3};
const assignedObject = Object.assign({}, obj, obj2);
console.log(assignedObject) // this logs {a: 1, b: 2, c: 3}
```

### With spread operator from ES8
```
const spreadObj = {
...obj,
...obj2
}
console.log(spreadObj) // this logs {a: 1, b: 2, c: 3}
```
Both result in the same object

### Merging several parameters with repetitive name
```
const defaults = {
    host: 'localhost',
    dbName: 'blog',
    user: 'admin'
};

const opt = {
    user: 'john',
    password: 'test'
};

```
We can add another variables:

``` 
const port = 8080;
const res = {...defaults, ...opt, port}; //which is equal to port: port
```

# Import / export

## Export by name
```
export const fnName = () => {}
```

will be imported as
```
import { fnName } from '...'
```

## Export default
```
export default (pr) => ...
```

will be imported as
```
import AnyFnName from '...'
```

## Export default several entities

```
const a = 42;
const fnName = () => ...

export default {
  a,
  fnName
}
```
will be imported as

```
import AnyFnName from '...'
```

and used as

```
AnyFnName.a
AnyFnName.fnName()
```

# Destructuring

## Object destructuring
### Nested level destructuring
<pre>
const person = {
    name: {
        first: 'Adam',
        last: 'Smith'
    }
};

const {name: {first, last} } = person;
console.log(first, last); // 'Adam Smith'
</pre>

Changing variables names

<pre>
const {name: {first: firstName, last: lastName} } = person;
console.log(firstName, lastName); // 'Adam Smith'
</pre>

Destructuring and setting default variables

<pre>
const {role = 'user'} = person;
console.log(role); // 'user'
</pre>

!Note: it works only in one layer nesting.
Take role that lies in permission object, but if there is no permission object in our person, we will get
error.
So, solution: give default value:
If there is no permission object, set it to empty object

<pre>
const {permission: {role = 'user'} = {} } = person;
console.log(role); // 'user'
</pre>

Elegant destructuring as a default parameters in function:
<pre>
function connect({
    host = 'localhost',
    port = 12345,
    user = 'guest'} = {}) {
        console.log('user:', user, 'port:', port, 'host:', host);
}
connect();
</pre>

Destructuring with rest parameter

<pre>
const farm = {
    duck: 'quack',
    dog: 'woff',
    mouse: 'squack'
}

const {duck, ...otherAnimals } = farm;
console.log(duck); // 'quack'
console.log(otherAnimals); // {dog: 'woff', mouse: 'squack'}
</pre>

## Array destructuring

<pre>
const fib = [1, 1, 2, 3, 5, 8, 13];
const [a, b, c] = fib;
console.log(a, b, c); // 1 1 2
</pre>

Taking out particular values
<pre>
const fib = [1, 1, 2, 3, 5, 8, 13];
const [, a, , b] = fib;
console.log(a, b); // 1 3
</pre>

#### new Array(3) vs [...Array(3)]
* new Array(3) is the same Array(3)
* Array(3) reserves an array with length of 3
* all elements will be just empty places, no values
* [... arr] creates new array and iterates over arr
*  when we iterate over [empty x 3] we actually will get [undefined, undefined, undefined]


Multi dimensional array

<pre>
const line = [[10, 17],[2, 5]];
const [[a1, a2],[b1, b2]] = line;
console.log(a1, a2, b1, b2);
</pre>

Default params
<pre>
const people = ['chris', 'sandra'];
const [a, b, c = 'guest'] = people;
</pre>

## Object-arrays destructuring
Get all the animals that say 'squeak'

<pre>
const dict = {
    duck: 'quack',
    dog: 'wuff',
    mouse: 'squeak',
    hamster: 'squeak'
};

const res = Object.entries(dict); //returns array key-value pairs
console.log(res); // [['duck', 'quack'],['dog', 'wuff']...];
res.filter((arr) => arr.[1] === 'squeak');
</pre>

Let's improve ```res.filter((arr) => arr.[1] === 'squeak');``` line using destructuring.

<pre>
res.filter(([, val]) => val === 'squeak');
</pre>


### Nested level destructuring
<pre>
const shape = {
    type: 'segment',
    coordinates: {
        start: [10, 15],
        end: [17, 15]
    }
};

const {coordinates: {start: [startX, startY], end: [endX, endY]} } = shape;
</pre>

# Parameters

## Default parameters
### ES5
Before, there was a lousy way to define default parameters for a function.
The solution was a play-around with undefined. If var count === undefined, var count = 10;
### ES6
In ES6 we can use defaults in function parameters:

```
function fetchOrders(count = 10; start = 0) {...}
fetchOrders(); // call with no arguments
```

## Rest parameter
gathers all parameters in array.
Consider this:
### ES5
```
function max() {
arguments //pseudo-array
var numbers = Array.prototype.slice.call(arguments);
// The slice() method returns a shallow copy of a portion of an array
console.log(numbers); // [1, 3, 3, 4]
}
max(1,3,3,4);
```

### ES6
Rest parameter that wraps args in array
```
function max(...numbers) {
    console.log(numbers);
}
max(1,3,3,4); //[1,3,3,4];
max(1); //[1];
max(); //[];
```

### Mixing different types of parameters:

```
function max(a, b, ...numbers) {
    console.log(numbers);
}
max(1, 3, 3, 4, 5); //1, 3, [3,4,5];
```

## Spread operator
Opposite to rest - It takes out parameters out of array.

Find the max value:
```
const arr = [1, 2, 3];
```

Math.max(); // takes the numbers, not the array

###ES5:
```
const result = Math.max.apply(Math, arr); //Syntax: function.apply(thisArg, [argsArray]);
```
###ES6:

```
const result = Math.max(...arr);
```

We can also join arrays:

```
const arr1 = [1,2,3];
const arr2 = [-1,20,3];
const result = Math.max(...arr1, ...arr2); //20
```

We can also combine:

```
const arr1 = [1,2,3];
const arr2 = [-1,20,3];
const result = Math.max(...arr1, 60, ...arr2, 44); //60
```

