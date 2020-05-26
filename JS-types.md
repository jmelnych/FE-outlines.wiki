There are 7 types in JS

| TYPE     |   TYPEOF      |    OTHER INFO  |
|:----------:|:-------------:|:------:| 
| |**Primitives — passed by value-copy**        |
| null     |  "object" * |    `null === null` //true     |
| undefined| "undefined" |                            |
| boolean  | "boolean"   |         |
| number   |  "number"   |NaN, which is not a proper number, still type of number `NaN === NaN` //false     |
| string   |  "string"   |   almost like an array, but not   |
| symbol   |  "symbol"   |    |
| |**Object — passed by reference**           |
| object   | "object"   | |
| |**Subtype of object**  
| array   | "object"   | Array-like: DOM collections, arguments of a function; `arr.length = 0` - to empty array| 
| function   | "object"   | function func(a,b) -> func.length // 2 - number of parameters|


## How to distinguish null from undefined?

Check it for falseness and being an object
`typeof maybeNull === "object" && ! maybeNull`


## Creating variables using literal notation vs constructor

* Via Literal notation:
```
var str = "I am a string";
typeof str; //"string";
str instanceof String; //false
```
* Via Constructor:
```
var strObj = new String("I am a string");
typeof strObj //"object";
strObj instanceof String; //true
```
