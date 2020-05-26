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