# Execution context, lexical environment

## Execution context
* defines `this`
* created and pushed to the stack when the function is executed
* popped from the stack when the function finishes execution

## Lexical environment
* holds identifier-variable mapping: composed of all the variables, fn declarations, arguments (local 
environment record)
* holds a reference to the outer environment (scope)
* holds a context - `this` binding (In the function execution context, the value of this depends on how the 
function is 
called)
* when the function finishes execution, all variables cease to exist in function lexical environment and memory
 frees 
 * we can save variables needed using closure
 
 In the function execution context, the value of this depends on how the function is called.
 If it is called by an object reference, then the value of this is set to that object, otherwise, 
 the value of this is set to the global object or undefined(in strict mode). 
 
 ``` 
 const person = {
   name: 'peter',
   birthYear: 1994,
   calcAge: function() {
     console.log(2019 - this.birthYear);
   }
 }
 person.calcAge(); 
 // 'this' refers to 'person', because 'calcAge' was called with //'person' object reference
 const calculateAge = person.calcAge;
 calculateAge();
 // 'this' refers to the global window object, because no object reference was given
 ```

# `This`
* `This` has not author-time but run-time binding
* Function invocation creates new execution context

Execution context, in its turn, contains the following information:
* where the function was called from (call-stack)
* how the function was invoked
* which parameters were passed
* `this` reference

## 4 rules for `this` binding
### 1 Default binding
Default binding implies that the function which is called in global context will
have `this` of `window` binding or `undefined` in strict-mode.

``` 
function foo() {
  console.log(this.a); //1
}

var a = 1;
foo();
```

### 2 Implicit binding (call-site has a context object)
Regardless of whether `foo()` is initially declared on `foo` or is added as a reference later,
like in the case below, the object itself not neither owns nor contains the function.
However, the call site uses the `obj` context to reference the function.

``` 
function foo() {
  console.log(this.a);
}

var obj = {
  a = 2,
  foo: foo
}

obj.foo(); //2
```

#### 2.1 Only the top/last level of object property reference chain matters

```
function foo() {
  console.log(this.a);
}

var obj2 = {
  a: 2,
  foo: foo
};

var obj1 = {
  a: 1,
  obj2: obj2,
  foo: foo
};

obj1.obj2.foo(); // 2
```
#### 2.2 Misunderstanding cases with lost `this`
When creating function reference/alias, forgetting about the call-site.

```
var obj = {
  a: 2,
  foo: function foo() {
    console.log(this.a);
    }
};

var a = 'global';

var bar = obj.foo; 
bar(); // 'global'
```
Passing a callback function will have the same effect, and its context will be in fact its place of 
invocation.

### 3 Explicit binding
Using *call, apply, bind*

Invoking `foo` with explicit binding by `foo.call(obj)` (or `apply` ) allows as to force its `this` to be 
`obj`.

#### 3.1 Hard binding
Once hard-bound context can no longer be overwritten with another.
Consider
```
function foo() {
  console.log(this.a);
}

var obj = {
  a: 2
};

var bar = function() {
  foo.call(obj);
}

bar.call(window);
```
No matter how you later invoke the fn `bar`, it will always manually invoke `foo` with `obj`.

#### 3.2 Bind
A simple bind helper for function foo that returns the sum of `this.a` and any argument passed to it:

``` 
function foo(sm) {
  return this.a + sm;
}

function bind(fn, ctx) {
  return function() {
    return fn.apply(ctx, arguments);
  }
}

var obj = { a: 2 };

var bar = bind(foo, obj);
bar(3); // 5
```

##### My favorite elegant binding function
(Yet, the implementation has the drawback, since it does not address the `new` treatment. Read more about it
 in the next step.)
``` 
function foo(sm) {return this.a + sm;}

Function.prototype.bind = function(ctx) {
  const fn = this;
  return function() {
    return fn.apply(ctx, arguments);
  }  
}

var obj = { a: 2 };

var bar = foo.bind(obj);
bar(3); //5

```

New build-in functions provide an optional context parameter. Such build-in functions are `forEach`, `map`,
 `reduce`, `some`, `every`.
 ```
function foo(el) {
  console.log (el +  this.desc);
}

var obj = { desc: 'awesome'};
 
 [1,2,3].forEach(foo, obj); // 1awesome, 2awesome, 3awesome
 ```
 
 ### 4 `New` binding
 
 When a function is invoked with `new` (constructor call) the following things are done automatically:
 1. A brand-new object is created
 2. Unless explicitly changed, new invoked function call *automatically* returns the newly constructed 
 object
 3. Newly constructed object `[[Prototype]]`-linked
 4. Newly constructed object is set as the `this` binding for that function call

``` 
function foo() {
  this.a = a;
}

var bar = new foo(2);
console.log(bar.a); // 2
```

* Explicit binding (call, apply, bind) takes precedence over implicit
* New binding is more precedent than implicit binding and explicit binding (with bind)!
Now, the drawback of my own written function is that it actually does not 

```
Function.prototype.bind = function(ctx) {
  const fn = this;
  return function() {
    return fn.apply(ctx, arguments);
  }
}

function foo(sm) {
  this.a = sm;
};

var obj1 = {};

var bar = foo.bind(obj1);
bar(1);
console.log(obj1.a); // 1
var baz = new bar(2);
console.log(obj1.a); //2 because I bind obj1 to bar
console.log(baz.a); //undefined, because it has written 2 to obj1, not to baz at all
```
## Partial application
One of the capabilities of bind is that any arguments passed after the first `this` binding argument are 
defaulted arguments to the underling function.
*That is the subset of curring.*

## Binding exception
*What if?*
* we pass null or undefined to call, apply or bind? - it fall to default binding
* indirect references
```
function foo() {
  console.log(this.a);
}

var a = 2;
var o = { a: 3, foo: foo };
var p = { a: 4 };
o.foo(); // 3
(p.foo = o.foo)(); // ?
```
The answer is 2.
What, but why? - Because we call it in global.
Surely, `p.foo = o.foo` and then `p.foo()` will result in 4.

## Arrow function
Consider the following:
```
function foo() {
  return (a) => {
    console.log(this.a);
  }
}

var obj1 = { a: 2 };
var obj2 = { a: 3 };

var bar = foo.call(obj1); //2
bar.call(obj2); //2 not 3!
```

The arrow function created in foo lexically captures whatever foo `this` at call time.

More examples can be found at 
[The Ultimate guide about this](https://ultimatecourses.com/blog/understanding-the-this-keyword-in-javascript)

## Check yourself
### SetTimeout

```
var obj1 = {
    a: 5,
    foo: function() {
        console.log(this.a);
} }
var obj2 = {
    a: 10,
    foo: function() {
obj1.foo();
    }
};
obj1.foo();
obj2.foo();
setTimeout(obj1.foo);
setTimeout(obj2.foo);
```

Do we loose `this` in setTimeout?

```
function fn() {
  var name = 1;
  setTimeout(function() {
    console.log('name', this.name); // ?
  }, 1000);
};

fn();
```
The answer is `undefined`.

Consider quite similar example, pay attention on how the variable is declared:
```
function fn() {
  name = 1;
  setTimeout(function() {
    console.log('name', this.name); // ?
  }, 1000);
};

fn();
```
### Binding

```
function f1(a,b) {
     console.log(a,b);
}

var f2 = f1.bind(null, "foo");
f2("bar", "baz"); // ?
```

### Callback functions

``` 
const greeter = {
 greet: function(name) {
    console.log('Hello,', name);
 },
 greetAll: function(names) {
    names.forEach(function(name) { //callback fn
        this.greet(name); // in this case, we are lossing context of this
    });
 }
}

greeter.greetAll(["Alice", "Bob", "Mark"]);
```

We lost the context of this.
With arrow functions, the context of this is saved, because arrow function save the context of lexical `this`:
``` 
 greetAll: function(names) {
    names.forEach((name) => this.greet(name));
 }
```
