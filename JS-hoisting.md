### Hoisting
*When variables travel up*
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