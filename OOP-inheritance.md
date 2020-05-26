## Having access to parent of the parent prototypal values
Let's say we want to have a function constructor Cat which inherits from Animal.
We also want that all the instances of Cat would have access to shared prototypal values of the Animal.
To do it, we need to make use of Animal constructor and make Cat.prototype to have access to its parent Animal.

```
function Animal(name) {
  this.name = name;
}
Animal.prototype.age = 1;

function Cat(name, color) {
  Animal.call(this, name); //It will set to the future instances all constuctor properties
  this.color = color;
}

Cat.prototype = new Animal(null); // or Object.create(Animal.prototype) -> pointing Cat's prototype to Animal
Cat.prototype.say = function(){console.log('meow')};

var catC = new Cat("Fluffy", "White");
catC.name; // Fluffy
catC.color; // White
catC.say(); // meow
catC.age; // 1
catC.hasOwnProperty("name"); // true
catC.hasOwnProperty("color"); // true
catC.hasOwnProperty("age"); // false
catC.__proto__ ; // Animal { name: null, say: [Function] }
```
Our goal is achieved, all instances of Cat has access to Animal methods/values in prototype.
However, there is one drawback of this approach. `catC.__proto__` points to Animal and the prototypal chain sequence is breached.

## Comply with a chain sequence
Instead of rewriting Cat.prototype

```
...

Cat.prototype.__proto__ = Animal.prototype;

var catC = new Cat("Fluffy", "White");
catC.__proto__ ; // Cat { say: [Function] }
catC.__proto__.__proto__ ; // Animal { age: 1 }

```
We need to maintain a prototypal chain. So all the instances of Cats have `__proto__` leading to Cat prototype whereas Cat `__proto__` leads to Animal prototype.
