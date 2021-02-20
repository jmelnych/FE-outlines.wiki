# Functions
Functions is a first-class object(citizen). It means it supports all the operational properties inherent to
other entities:
* being able to be assigned to a variable;
* pass as an argument;
* return from function;

## Function Declaration vs Expression
Function declaration always has name, like so:
`function foo() {...}`

However, function expression are the 3 following:
Function that set to variable:
`var foo = function(){...}`
Self-invoking function (even the name is present, it bound to its inner scope:
`(function foo(){...})()`
Anonymous functions:
`setTimeout(function(){...}, 1000);`




# Borrow methods
Borrow methods from `array` method by using the following:
 * `Array.prototype.methodName.call/apply(onWhat, arguments)
 * `[].methodName.call/apply(onWhat, arguments)`

```
function sum() {
	const reducer = (accumulator, currentValue) => accumulator + currentValue;
	return Array.prototype.reduce.call(arguments, reducer, 0);
}

console.log(sum(3, 4, 6)); //13
console.log(sum(2, 5)); // 7
console.log(sum(1, 1, 1, 1, 4)); // 8
```

**Often you may notice the `slice` method is very popular.**
```
function fn() {
 const arr = Array.prototype.slice.call(arguments); //get a shallow copy of our arguments to arr
 arr.push('anything');
}
```
 Why is it so?
It is pure method of the array, given no arguments it creates a copy.


##ES6 solution
`Array.from()`

That will convert arguments into a proper array for further manipulations

```const arr = Array.from(arguments)```



Why ?
```var tahoe = {
resorts: ["Kirkwood","Squaw","Alpine","Heavenly","Northstar"], 
print: (delay=1000)=> {
setTimeout(() => { console.log(this === window)
}, delay) }
tahoe.print()
}
```

Why `this` is a `window` in setTimeout, whereas changing print to a regular function fixes the issue?
