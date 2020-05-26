## Scope
* scope is a part of function lexical environment that pertains to variable visibility
* if variables are not found in the current lexical environment, JS engine can looks up in outer environment
* local variables with the same name as variables higher up the scope chain take precedence

What will be logged?
``` 
var a = 1;
function fn(a) {
  console.log(a);
}
fn();
```

The answer is `undefined`.

