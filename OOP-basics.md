Basic OOP principles
* Encapsulation - a private entity of the class, that should not be changed outside.
* Inheritance - an ability of a class/object to be based on another class/object. For code reuse.
* Polymorphism - a realization of a method by different implementations.
* Abstraction - separation concept from its instance? or realization.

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
    inherited: drive() //it calls the drive from Vehicle class; parent drive calls ignition method, but used child's ignition, not the parent's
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
