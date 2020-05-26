## Main players in object-oriented programming in JS

* function which becomes a blue-print, a constructor (all functions have prototype)
* created instances by that blueprint
* shared methods are written on a function prototype
* static props/methods

## Constructors return `this` unless told explicitly another

When we create a new instance, we use `new` keyword. We can play around with omitting `new` keyword

```
function createAnimal(name, voice) {
    const result = {};
    result.name = name;
    result.voice = voice;
    return result;
}

const dog = createAnimal('Dog', 'woof');
console.log(dog.name) // Dog
```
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

Constructors implicitly return `this`, even when you don’t have a return statement in the function. But you can return any other object of your choice.
As can you see, you have the freedom to return any object in your constructors, as long as it’s an object. Attempting to return something that’s not an object (like a string or a boolean false, for example) will not cause an error but will simply be ignored, and the object referenced by this will be returned instead.

## Instead of writing on the prototype: Storing shared methods in a shared object

Object.create() is what basically happens when we call `new` to create our instance.

```
const animal = {
    say: function() {
         console.log(this.name, 'goes', this.voice);
    }
};

function createAnimal(name, voice) {
    const result = Object.create(animal); //setting animal prototype to result
    result.name = name;
    result.voice = voice;
    return result;
}

const dog = createAnimal('Dog', 'woof');
dog.say();
```

## Using `new` keyword

```
function Animal(name, voice) {
    this.name = name;
    this.voice = voice;
 // no need to write return, it returns automatically
}

Animal.prototype.say = function() {console.log(this.name, 'goes', this.voice);}

dog = new Animal('Dog', 'woof');
dog.say();
```

### Overwrite all prototypes:
```
const obj = Object.create(null);
console.log(obj.toString());
```
