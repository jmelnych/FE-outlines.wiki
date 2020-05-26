## Key concepts of objects:

* {} is not only the one possible object. We can also have build-in objects such as String, Number, Boolean, Object, Function, Array, Date, RegExp, Error;
* Property access `.` or `[]` - for computed property names
* Keys are always strings, otherwise converted to strings `myObj[true]` will go for "true" key;
* Function expressions inside objects (methods): `fn: function(){}` for ES5 and `fn(){}` for ES6+;
* Objects are passed by reference
```
var foo = {n: 1};
var bar = foo; //points to the same obj
foo.m = 3; // prop added to the same obj
foo = {n: 2}; // if we consider `foo` as a pointer, we may say its value is rewritten
console.log(foo); // new rewritten value
console.log(bar); // points to the old value
```
* Obsolete way to copy an object `var newObj = JSON.parse(JSON.stringyfy(obj))`;
* Use `Object.assign()`


## Property descriptors
To get prop descriptors, use `Object.getOwnPropertyDescriptor(ObjName, propName);`
```
var myObj = {
  a: 2
}
```
For the following object `myObj` property `a` the basic prop behavior is:
```
Object.getOwnPropertyDescriptor(myObj, "a");
{
  value: 2,
  writable: true,
  enumerable: true,
  configurable: true
}
```

Use `defineProperty()` to change the basic behavior:
* Writable - the ability to change value
* Configurable - the ability to redefine with `defineProperty`. If false, we cannot switch it back. But we
can change writable from `true` to `false` (but not back).
Moreover, configurable `false` prevents the ability to delete property `delete myObj.a`
* Enumerable - whether it shows in `for... in loop`. Still accessible

## Immutability
* `Object.preventExtensions()` - to not be able to add any other props.
* `Object.seal()` - preventExtensions + configurable false so no delete option, yet you can still modify
the existing values.
* `Object.freeze()` - Object.seal + writable false - this is the highest level of immutability so far

## Enumeration
* `('a' in myObj); // true`  - and also consult the prototype chain
* `myObj.hasOwnProperty('a')` - do not consult the prototype chain
* `Object.keys()` - returns array of all enumerable properties
* `getOwnPropertyNames()` - returns array of all properties


Good article-summary about assign, create, keys, values, entries, freeze and seal
[here](https://www.digitalocean.com/community/tutorials/how-to-use-object-methods-in-javascript).

## Object prototypes

When JS tries to find a property of an object, in the first place it checks the object.
If there is no property, JS will go to check whether our object is somewhere in its prototype. An object itself doesn't have a prototype, but it has __proto__ property which is a link to prototype.

JS goes up to look up for the property there.

## Assigning prototype manually
Object.create() - creates a new object, using an existing object as the prototype of the newly created object
 
### An old option to set prototype with Object.setPrototypeOf

```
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

dog.say();
```
