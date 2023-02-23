# Functional Programming

Functional programming falls under the umbrella of *declarative* programming paradigms: it’s a paradigm that expresses a set of operations without revealing how they’re
implemented or how data flows through them.

The more popular models today are *imperative *or *procedural* and are supported in most structured and object-oriented languages like **Java, C#, C++,** and others. Imperative programming treats a computer program as merely a sequence of top-to-bottom statements that changes the state of the system in order to compute a result.

> In OOPs everything revolves around the classes and objects. Similarly, in functional Programming, everything is totally focused on writing more compounded and pure functions.

In the context of JavaScript Functional Programming is well implementable because in JavaScript functions are **first-class citizens**. This means that we can work with functions in JavaScript in the same way as variables.

The Goal of Functional Programming is to **abstract control flows and operations on data** with functions in order to **avoid side effects** and **reduce mutation of state** in your application.

### Example:    

```js
// Imperative Programming
var array = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9];
for(let i = 0; i < array.length; i++) {
 array[i] = Math.pow(array[i], 2);
}
console.log(array); //-> [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

//Declarative Programming
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9].map(
function(num) {
return Math.pow(num, 2);
}); 
//-> [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
```

### Pure Function

A pure function is a function that has the following qualities :

1. It depends only on the input provided and not on any hidden or external state that may change during its evaluation or between calls.
  
2. It doesn’t inflict changes beyond its scope, such as modifying a global object or a parameter passed by reference. (Side Effect's).
  
3. It will always give the same result on the same set of arguments passed to it.
  

```js
// Impure Function
const a = 10;
function add(b){
    console.log(a+b);   
}
add(3);


const count = 5;
function counter(){
    return count++;
}
count();

// Pure Function
// 13
function add(a,b){
    console.log(a+b);
}
add(7,6);
// 13 
```

The function `add(b)` is dependent on the global variable `a`.

The function `counter()` is creating a side effect by modifying a global variable `count`.