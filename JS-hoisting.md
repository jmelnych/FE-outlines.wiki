## Hoisting
*When variables travel up*

Let's start with a short quiz. What is alerted in each case?
Steps:
1. Move all
function declarations(with body),
function expressions (vars)
and vars up

1.1. If variable and function have the same name, the function will be prior (unless variable assigned a name).

2. Line by line, move down the JS code:
assign values for function expressions and vars.
If return, we've done with the function.


Question 1:
```
function foo(){
    function bar() {
        return 3;
    }
    return bar();
    function bar() {
        return 8;
    }
}
alert(foo());
```
Question 2:
```
function foo(){
    var bar = function() {
        return 3;
    };
    return bar();
    var bar = function() {
        return 8;
    };
}
alert(foo());
```
Question 3:
```
alert(foo());
function foo(){
    var bar = function() {
        return 3;
    };
    return bar();
    var bar = function() {
        return 8;
    };
}
```
Question 4:
```
function foo(){
    return bar();
    var bar = function() {
        return 3;
    };
    var bar = function() {
        return 8;
    };
}
alert(foo());
```

If you didn’t answer 8, 3, 3 and [Type Error: bar is not a function] respectively,
lean more [here](https://javascriptweblog.wordpress.com/2010/07/06/function-declarations-vs-function-expressions/)

## Hoisting difference between var, let/const
 * var, var that holds function expressions and function declaration (with all the body) are hoisted 
 withing lexical environment
 * `let` and `const` do not get hoisted
 * `let` and `const` are constrained to its block {}, creating a new lexical environment
 
 ``` 
 function ho() { 
   console.log(a);
   let a;
   a = 5;
 }
 ho(); // Uncaught ReferenceError: a is not defined
 ```
 Because let don't get hoisted.
 * var, var that holds function expressions and function declaration (with all the body) are hoisted 
 withing lexical environment
 * `let` and `const` do not get hoisted
 * `let` and `const` are constrained to its block {}, creating a new lexical environment
 
 ``` 
 function ho() { 
   console.log(a);
   let a;
   a = 5;
 }
 ho(); // Uncaught ReferenceError: a is not defined
 ```
 Because let don't get hoisted.

## More about Hoisting

1. Question 1
```
var foo = 1;
var func = function() {
      console.log(foo);
      var foo = 2;
      console.log(foo);
}

func();
```

2. Question 2
```
var foo = 1;
function bar() {
    console.log(foo);
     if (!foo) {
        var foo = 10;
    }
console.log(foo);
}
bar();
```

Answers:
* Question 1: undefined, 2
* Question 2: undefined, 10

Explanation for Question 1:
```
var foo = 1;
var func = function() {
    //foo declaration is hosted here
      console.log(foo); // it comes as undefined
      var foo = 2; // here it finally gets its value
      console.log(foo); //2
}
func();
```

Explanation for Question 2:
```
var foo = 1;
function bar() {
    //foo declaration is actually hosted here
    console.log(foo); // and it comes as undefined
     if (!foo) { //it equals to truth
        var foo = 10; //and here it finally gets its value
    }
console.log(foo); // so we can see 10 here
}
bar();
```
## If var and func declaration have the same name?
Function declaration takes precedence over variable declarations (but not over variable assignment).
So, if we have variable and function with the same name, the function will be in priority.
```
function bar() {
    return foo;
    foo = 10;
    function foo() {}
    var foo = '11';
}
alert(typeof bar());
```
