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
