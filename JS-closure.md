# Closure

Closure is based on the concept of scope.
Scope in JS is created by function.
The omnipotent power of closure occurs whenever we can execute a function somewhere else, but still have an
 access to the entities that do not belong to the place where function is called.

To create such a situation, we need to have a reference to the function.
So, basically, we return or import somehow an inner function from the outer function.
Whenever we transport an inner function outside of its lexical scope, it will maintain a scope reference to
 where it was originally declared.
 
 ```
var fn;
 
function foo() {
  var a = 2;

  function baz() {
    console.log(a);
  }

  fn = baz;
}
 
foo();
fn(); // 2
 ```
