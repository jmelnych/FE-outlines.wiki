# Event loops

![event-loop](event_loop.png)

[more from JS conf by Philip Roberts](https://www.youtube.com/watch?v=8aGhZQkoFbQ)

setTimout(function, ms);

What will be the result:

```var person = {
 name: 'name',
 getName: function (v) {
  console.log(this.name + v);
 }
}

setTimeout (person.getName, 0);
setTimeout (function () { return person.getName(1); }, 1); 
setTimeout (person.getName(2), 5000); 
setTimeout (() => person.getName(3), 6);
```

answer:
```
name2 (because it called imeddiately)
nameundefined (0 seconds)
name1 (1 mili second respectively)
name3 (6 mili seconds)
```


# setTimeout

The code below cover the concept of closure, reference and event loop.
 
```
for (var i = 0; i < 3; i++) {
    setTimeout(function() {
       console.log(i); //always be 3
    }, 1000)
}
 ```
 
### Event loop
setTimeout is async method that goes to event loop and executes only 
after the code in thread finishes.

### Reference to the outer scope
setTimeout looks up for the value of i in the parent context - window, and
by that time it is 3.
We can fix it by wrapping our function in self-infoking function, passing ```x``` as an argument. setTimeout will find x in its parrent context, in scope - each time it will be a new x.

A workaround will be to create a new scope each time, so the SetTimeout will have access to its own `i` 
which is different each time.

* use `let`
* use wrapper function
```
for (var i = 0; i < 3; i++) {
	(function(x) {
	    setTimeout(function() {
	       console.log(x); //(unique value of x)
	    }, 1000)
	}(i));
}
 ```
 
## `this` in setTimeout
 Code executed by setTimeout() is called from an execution context separate from the function from which setTimeout was called. 
