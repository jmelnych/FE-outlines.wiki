Basic OOP principles
Encapsulation - private entity of the class, that should not be changed outside.
Inheritance - an ability of a class/object to be based on another class/object. For code reuse.
Polymorphism - a realization of a method by different implementations.
Abstraction - separation concept from its instance? or realization.

# Object-oriented basics in programming: Inheritance and polymorphism

*Relative polymorphism* implies that any method can reference another method (of the same/different name) at
 the higher level of the inheritance hierarchy.

Pseudo code for basic class `Vehicle`:
```
class Vehicle {
  engines = 1

  ignition() {
    output('Turning on my engine')
  }

  drive() {
    ignition()
    output('Steering and moving forward!')
  }
}
```
Child `Car` class inherits from `Vehicle`, overrides `drive` method, but calls the parent also:
```
class Car inherits Vehicle {
  wheels = 4

  drive() {
    inherited: drive() // - aka super: relative polymorphism. overrides, but call parent method
    output('Rolling on', wheels, 'wheels!')
  }
}
```
Child `SpeedBoat` class inherits from `Vehicle`.
Inside `pilot`, a relative-polymorphic reference is made to parent's version of `drive`. Which
version of `ignition` will be called, the one from `Vehicle` or the one from `SpeedBoat`?

```
class SpeedBoat inherits Vehicle {
  engines = 2

  ignition() {
    output('Turning on my', engines, 'engines')
  }

  pilot() {
    inherited: drive() //it call the drive from Vehicle class; parent drive calls ignition method, but used child's ignition, not the parent's
    output('Speeding through the water!')
  }
}
```
It uses the `SpeedBoat` version.
The definition of the method changes based on which class you're referencing the instance of.

## Explicit/Implicit mixins

* Explicit mixin() - copies all methods from one obj to another
* Parasitic inheritance - instantiate an instance of a parent within a child class and
* Implicit mixin() - uses `call` or `apply`

# OOP in JS

## Classes ES5 vs ES6

| Animal 1     | Animal 2     | Animal 3     |
| ------------ |:------------:| ------------:|
| name: Dog    | name: Cat    | name: Bird   |
| voice: woof  | voice: meow  | voice: tweet |
| say()        | say()        | say()        |


No need to keep its own copy of say method, animals can share it.


| Animal Prototype    |
| ------------ |
| say()        |

When JS tries to find a property of an object, in the first place it checks the object.
If there is no property, JS will go to check whether our object has prototype. If it does,
JS goes up to look up for the property.
### Object.setPrototypeOf

<pre>
const animal = {
    say: function() {
         console.log(this.name, 'goes', this.voice);
    }
};

const dog = {
    name: 'Dog',
    voice: 'woof'
};
Object.setPrototypeOf(dog, animal);

const cat = {
    name: 'Cat',
    voice: 'meow'
};
Object.setPrototypeOf(cat, animal);

dog.say();
cat.say();
</pre> 

However, Object.setPrototypeOf is not the best practice.
Instead, it's better to use Object.create()

### Object.create

<pre>
const animal = {
    say: function() {
         console.log(this.name, 'goes', this.voice);
    }
};

const dog = Object.create(animal);
dog.name = 'Dog';
dog.voice = 'woof';

dog.say();
</pre> 

This what basically hepens when we call `new` to create our instance.
 

### Manually written Function-constructor (instead of new): Object.assign()

<pre>
const animal = {
    say: function() {
         console.log(this.name, 'goes', this.voice);
    }
};

function createAnimal(name, voice) {
    const result = Object.assign(animal);
    result.name = name;
    result.voice = voice;
    return result;
}

dog = createAnimal('Dog', 'woof');
dog.say();
</pre> 

Constructors implicitly return this (see the code below), even when you don’t have a return statement in the function. But you can return any other object of your choosing.
In the example above, this `name` property will be ignored because the constructor decides to return another object instead:
```
const Objectmaker = function () {
    this.name = "This is it";
    let that = {};
    that.name = "And that's that";
    return that;
    };

let o = new Objectmaker(); console.log(o.name); // "And that's that"
```
As can you see, you have the freedom to return any object in your constructors, as long as it’s an object. Attempting to return something that’s not an object (like a string or a boolean false, for example) will not cause an error but will simply be ignored, and the object referenced by this will be returned instead.

### Using `new` keyword

<pre>
function Animal(name, voice) {
//with ```new```, JS automatically makes Object.assign, and it we can refer to it with this keyword
    this.name = name;
    this.voice = voice;
 // no need to write return, it returns automatically
}

Animal.prototype.say = function() {console.log(this.name, 'goes', this.voice);}

dog = new Animal('Dog', 'woof');
dog.say();
</pre> 

Overwrite all prototypes:
<pre>
const obj = Object.create(null);
console.log(obj.toString());
</pre>

## Classes in ES6

Reserved word `class` is a syntax sugar for OOP aproach.

<pre>
class Animal {
    constructor(name, voice){
        this.name = name;
        this.voice = voice;
    }
    say() {
        console.log(this.name, 'goes', this.voice);
    }
}
</pre> 

Now we can create another child class that will inherit its parent constructor automatically. We don't have
 to write it if we are going to use the same constructor.

<pre>
class Bird extends Animal {
    //automatically inherit the Animal constructor 
}

const duck = new Bird('duck', 'quack');
duck.say(); // 'duck goes quack';
</pre> 

So, we can infere that duck inherit `say` method from the Animal.
The prototype chain looks like the following:

```duck -> Bird.prototype -> Animal.prototype -> Object.prototype -> NULL```

If we need to create our own constructor in Bird class, we have to use `constructor`, as well as `super` word:

<pre>
class Bird extends Animal {
    constructor(name, voice, canFly) {
        super(name, voice);
        super.say(); // 'duck goes quack';
        this.say(); // 'Birds don't like to talk';
        this.canFly = canFly;
    }
    say() {
        console.log('Birds don't like to talk');
    }
}

const duck = new Bird('duck', 'quack', false);
duck.say(); //'Birds don't like to talk';
</pre>

Using `super` keyword, we can access any method from our parent constructor.
Besides, in child we can override methods from parent.

