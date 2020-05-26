## Classes in ES6

Reserved word `class` is a syntax sugar for OOP aproach.

```
class Animal {
    constructor(name, voice){
        this.name = name;
        this.voice = voice;
    }
    say() {
        console.log(this.name, 'goes', this.voice);
    }
}
```

Now we can create another child class that will inherit its parent constructor automatically. We don't have
 to write it if we are going to use the same constructor.

```
class Bird extends Animal {
    //automatically inherit the Animal constructor 
}

const duck = new Bird('duck', 'quack');
duck.say(); // 'duck goes quack';
```

So, we can infer that duck inherits `say` method from the Animal.
The prototype chain looks like the following:

```duck -> Bird.prototype -> Animal.prototype -> Object.prototype -> NULL```

If we need to create our own constructor in Bird class, we have to use `constructor`, as well as `super` word:

```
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
```

Using the `super` keyword, we can access any method from our parent constructor.
Besides, in a child we can override methods from parent.
