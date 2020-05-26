# Pure functions ES5 - ES next

## Objects
### Merging objects in ES5 with Object.assign()
Assume we need to merge two object into a new one:
```
const obj = {a: 1, b: 2};
const obj2 = {c: 3};
```

Object.assign allows us to merge object properties.
This method is used to SHALLOW copy the values of all ENUMERABLE own properties
Object.assign returns the first argument (and all that will be added/changed). If props already exists, it
will be overwritten the most right one. Otherwise, added.

```
const assignedObject = Object.assign({}, obj, obj2);
console.log(assignedObject) // this logs {a: 1, b: 2, c: 3}
```
#### with spread operator from ES8
```
const spreadObj = {
...obj,
...obj2
}
console.log(spreadObj) // this logs {a: 1, b: 2, c: 3}
```
Both result in the same object

## Array
Do the same with arrays
### Merging arrays in ES5:
```
const arr1 = [1,2,3];
const arr2 = [-1,20,3];
const newArr = arr1.concat(arr2);
```
The concat() method is used to merge two or more arrays. This method does not change the existing arrays,
but instead returns a new array.
#### in ES6:

`const newArr = [...arr1, ...arr2];`

###  We can also combine with primitive:
`const newArr = [...arr1, 50, ...arr2, 60];`

### Or with objects
```
todos: [
    ...state.todos,
    {
        text: action.text,
        completed: false
    }
]
```

# Good practises and optimization in functions

## Content
* Avoiding globals (always use var, let or const)
* Using single var declarations (var a = 1,
                                   b = 2,
                                   sum = a + b...)
* Pre-caching length in loops
* Using literal notations over constructor notation
* Self-Invoking Constructor for those, who forget `new`
* Self-defining functions
* Memoization pattern
* Curring

## Optimization at micro level
### Pre-caching length in loops

The trouble with collections is that they are live queries against the underlying docu- ment (the HTML page).
This means that every time you access any collection’s length, you’re querying the live DOM, and DOM
operations are expensive in general.
That’s why a better pattern for for loops is to cache the length of the array (or collection) you’re iterating
over, as shown in the following example:
```
for (var i = 0, max = myarray.length; i < max; i++) {
  // do something with myarray[i]
}
```
This way you retrieve the value of length only once and use it during the whole loop.

### Literal notation over Object constructor
<em> Why `const obj = {}` is always better than `const obj = new Object()` :</em>

Another reason for using literals as opposed to the Object constructor is that there is no scope resolution.
Because it’s possible that you have created a local constructor with the same name, the interpreter needs to
look up the scope chain from the place you are calling Object() all the way up until it finds the global
Object constructor.

#### Micro-optimizations

Two variations of the for pattern introduce some micro-optimizations because they:
* Use one less variable (no max)
* Count down to 0, which is usually faster because it’s more efficient to compare to 0 than to the length of
the array or to anything other than 0

```
var i, myarray = [];
for (i = myarray.length; i--;) {
   // do something with myarray[i]
}
```
These are micro-optimizations and will only be noticed in performance-critical operations.

#### hasOwnProperty()
When you’re not sure about the contents of the object (and its prototype chain), you’re safer just adding the
hasOwnProperty() check.

```
var man = {
  hands: 2,
  legs: 2,
  heads: 1
};

// somewhere else in the code a method was added to all objects
if (typeof Object.prototype.clone === "undefined") {
	Object.prototype.clone = function () {};
}

for (var i in man) {
  if (man.hasOwnProperty(i)) { // filter
  console.log(i, ":", man[i]); // hands : 2, legs : 2, heads : 1
}
```

### Self-Invoking Constructor
In the constructor you check whether this is an instance of your 
constructor, and if not, the constructor invokes itself again, this time properly with new:
```
function Waffle() {
  if (!(this instanceof Waffle)) {
    return new Waffle();
  }
  this.tastes = "yummy";
}

Waffle.prototype.wantAnother = true;

var first = new Waffle(),
second = Waffle();
console.log(first.tastes); // "yummy"
console.log(second.tastes); // "yummy"
console.log(first.wantAnother); // true
console.log(second.wantAnother); // true
```

## Function Patterns

### Self-Defining Functions
Functions can be defined dynamically and can be assigned to variables. If you create a new function and assign
it to the same variable that already holds another function, you’re overwriting the old function with the new
one. In a way, you’re recycling the old function pointer to point to a new function. And all this can happen
inside the body of the old function. In this case the function overwrites and redefines itself with a new
implementation.

```
var scareMe = function () {
  alert("Boo!");
  scareMe = function () {
    alert("Double boo!");
  };
};

scareMe(); // Boo!
scareMe(); // Double boo!

```

### Memoization
Functions are objects, so they can have properties. 
They do have properties and methods out-of-the-box. For example,
every funcion automatically gets a length property containing the number of arguments the function expects:
```
function func(a, b, c) {} 
console.log(func.length); // 3
```
You can add custom properties to your functions at any time. One use case for custom properties is to cache
the results (the return value) of a function, so the next time the function is called, it doesn’t have to
redo potentially heavy computations. Caching the results of a function is also known as memoization.
```
var myFunc = function (param) {
  if (!myFunc.cache[param]) {
     var result = {};
     // ... expensive operation here!
     myFunc.cache[param] = result;
  }
  return myFunc.cache[param];
};
// cache storage
myFunc.cache = {};
```

### Curring
Applying function and partial realization
```
function schonfinkelize(fn) {
  var slice = Array.prototype.slice;
  var stored_args = slice.call(arguments, 1);
  return function () {
    var new_args = slice.call(arguments);
    var args = stored_args.concat(new_args);
    return fn.apply(null, args);
  };
}

function add(x, y) {
	return x + y;
}

var newadd = schonfinkelize(add, 5);
newadd(4);
```
# Object Creation Patterns

### Prototypes and Privacy
```
function Gadget() {
	// private member
	var name = 'iPod';
	// public function
	this.getName = function () {
		return name;
	};
}

Gadget.prototype = (function () { // private member
	var browser = "Mobile Webkit"; // public prototype members
	return {
		getBrowser: function () {
		    return browser;
		}
	};
}());

var toy = new Gadget();
console.log(toy.getName()); // privileged "own" method
console.log(toy.getBrowser()); // privileged prototype method
```

### Static methods

Method on class

```
var Gadget = function () {
	...
};
// a static method
Gadget.isShiny = function () {
  return "you bet";
};
```

### Chaining

When you create methods that have no meaningful return value, you can have them return this, the instance of the object they are working with. This will enable consumers of that object to call the next method chained to the previous:

```
var obj = {
  value: 1,
  increment: function () {
    this.value += 1;
    return this;
  },
  add: function (v) {
    this.value += v;
    return this;
  },
  shout: function () {
    alert(this.value);
  }
};

obj.increment().add(3).shout(); // 5
```
# Revealing module

This pattern is based on the concept of closure.
We encapsulate private variables inside a function scope,
and return other function that have access over lexical environment.

``` 
function coolModule(){
  var smth = 'cool';
  var another = [1, 2, 3];
  
  function doSmth () {
    console.log(smth);
  }
   
  function doAn () {
    console.log(another);
  }
  
  return {
    doSomething: doSmth;
    doAnother: doAn;
  }
}

var foo = coolModule();
foo.doSomething(); // smth
foo.doAnother(): // [1, 2, 3];

```

It has to be invoked for there to be a module instance created.
Without the execution of the outer function (`var foo = coolModule();`)
the creation of the inner scope and the closure would not occur.

We return an object, that is like a public API for our module. 
