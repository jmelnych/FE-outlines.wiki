# Promises

Async happens in unknown time.

## Promise constructor
* Promise constructor receives one callback function with 2 parameters (which are functions).
* Promise can be only either resolved or rejected ONCE.

``` 
const promise = new Promise (function(resolve, reject) {
    // async work happens here
  if (ok) {
    resolve('all good');
  } else {
    reject(error);
  }
})
```

* ! Note: Promises execute in main thread (can be blocking), so don't execute long running manipulations 
there.
We don't gain anything from wrapping work in the main thread in a promise. The work happens syncronously and
still will lead to a janky experience.

Exercise for warm up:

```
Promise.resolve()
.then(() => console.log(1)) 
.catch(() => console.log(2)) 
.then(() => console.log(3))
```

```
Promise.reject()
.then(() => console.log(4)) 
.catch(() => console.log(5)) 
.then(() => console.log(6)) 
.catch(() => console.log(7))
```

## Handling promise resolution: callbacks or with catch
###  1. Handle promise resolve || reject with callback functions in `then`
* `resolve` leads to the next `then`
* `then` receives 2 parameters, both optional: function(result) & function(error)
* If promise resolves, the first function will be called; if promise rejects, the second function will be 
called

``` 
promise
  .then(function(result) {
    console.log(result);
  }, function(error) {
    console.log(error);
  })
```
### 2. Handle promise reject in `catch`
Alternatively, we can use `catch` instead of second parameter callback function to `then`.

``` 
promise
  .then(function(result) {
    console.log(result);
  })
  .catch(function(err) {
     console.log("It failed!", err);
   })
```

## Promise parameters
* Any values passed to resolve or reject will be received as an argument by the subsequent `.then` or `
.catch`. If we pass nothing, the following function receives `undefined`.
* We can pass promise as an argument. `then` or `catch` will be executed only after this new promise 
resolves (or gets rejected).


## Execution sequence
Promise resolves or rejects ONCE, however, JS engine doesn't stop executing the promise.

Exercise: what will be the output in console log?
``` 
new Promise(function(resolve) {
  console.log('first');
  resolve();
  console.log('second');
}).then(function() {
  console.log('third');
});

```
Answer: all words will be console.logged in a sequence first, second, third.
Read more on the sequence output [task and micro tasks](event_loop.md).

Here is a simulation async with timeout. Note that first we will see response from promise 'finish'
(micro-task) and 'this (window)' afterwards.

``` 
  function wait(ms) {
    return new Promise(function(resolve, reject) {
        window.setTimeout(function() {
          console.log(this); // window (global object)
          resolve();
        }, ms);
    })
  }

   var milliseconds = 2000;
   wait(milliseconds).then(console.log('finish!'));
```

## Series vs Parallel Requests
Consider the following:
``` 
getJSON('https://somedata')
  .then(function(response) {
    response.results.forEach(url => {
      getJSON(url)
        .then(drawItem)
      }
    )
  })
```
The problem with this code is items will be crated in random order. Remember, you cannot predict the order 
in which requests will return. 

Read more [code and explanation](https://developers.google.com/web/fundamentals/primers/promises) by Jake 
Archibald;

His amazing article with examples about [tasks and microtasks](https://jakearchibald.com/2015/tasks-microtasks-queues-and-schedules/)

