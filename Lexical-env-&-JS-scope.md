## Lexical environment
The lexical environment is a mapping of Identifiers to specific variables/functions based upon the lexical nesting structure
## Scope
* scope is a part of (function) lexical environment(defined by curly brackets {} of a function, not of a `if(){}` statement except for let/const) that pertains to variable visibility
* if variables are not found in the current lexical environment, JS engine looks up in the outer environment (scope)
* local variables with the same name as variables higher up the scope chain take precedence (shadowing)

## Shadowing with parameters
What will be logged?
``` 
var a = 1;
function fn(a) {
  console.log(a);
}
fn();
```

The answer is `undefined`.

## Scoping rules for var and let/const
The main difference is scoping rules. Variables declared by var keyword are scoped to the immediate function body (hence the function scope) while let variables are scoped to the immediate enclosing block denoted by `{ }` (hence the block scope).

