## Comply with a chain sequence

Say you want to create a constructor function that "inherits" from another constructor function.

```
function Animal(name) {
  this.name = name;
}
Animal.prototype.age = 1;

function Cat(name, color) {
  Animal.call(this, name); //calling parent function passing `this`. It will set to the future isntance this all constuctor properties
  this.color = color;
}

// Cat.prototype = new Animal(null); // rewriting Cat's prototype
// Cat.prototype.constuctor = Cat; // optional: set back Cat's constructor since you just rewrote it (just in case we use constructor)

Cat.prototype.__proto__ = Animal.prototype; // Another way setting it to __proto__
Cat.prototype.say = function(){console.log('meow')};

var catC = new Cat("Fluffy", "White");

console.log(Cat.prototype);
catC.say();
```
We need to maintain a prototypal chain. So all the instances of Cats have `__proto__` leading to Cat prototype whereas Cat `__proto__` leads to Animal prototype.

```
var catC = new Cat("Fluffy", "White");

catC.name; //Fluffy
catC.color; //White
catC.age; //1
catC.hasOwnProperty("name"); //true
catC.hasOwnProperty("color"); //true
catC.hasOwnProperty("age"); //false
```