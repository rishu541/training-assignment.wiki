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

Referential Transparency

Referential transparency is a more formal way of defining a pure function. *Purity* in this sense refers to the existence of a pure mapping between a function’s arguments and its return value. Hence, if a function consistently yields the same result on the same input, it’s said to be *referentially transparent*.

**Example**

```js
var counter = 0;
function increment(){
    return ++counter;
}

var increment = counter => counter + 1;
```

- The first `increment` function is dependent on the external variable counter.
  
- After removing its dependent state the outer variable and making it an explicit formal parameter of the function signature.
  
- Now the second `increment` is totally independent of the external variable and will create generate the same output with the same arguments.
  

### Immutability

*Immutable* data is data that can’t be changed after it’s been created. In JavaScript, all primitive types (String, Number, and so on) are inherently immutable. But other objects, like arrays, aren’t immutable, even if they’re
passed as input to a function.

**Example**

```js
const Bike = {
  model: 'Ninja',
  year: 2020
  };

const newBike = car;
  newBike.model = 'Royal Enfield';
```

There are few libraries like Immutable.js available for brining immutability in JavaScript. We can also rely on the on vanilla JavaScript.

```js
const Bike = {
  model: 'Ninja',
  year: 2020
  };

const newBike = Object.assign({}, bike, {
  model: 'Royal Enfield'
  })
```

### Substitutability

### Recursion

### First-Class and High-Order Function

### Strict versus non-strict Evaluation

Functional languages can be categorized by whether they use *strict (eager)* or *non-strict (lazy)* evaluation, concepts that refer to how function arguments are processed when an expression is being evaluated. The technical difference is in the [[denotational semantics](https://en.wikipedia.org/wiki/Denotational_semantics)](https://en.wikipedia.org/wiki/Denotational_semantics "Denotational semantics") of expressions containing failing or divergent computations. Under strict evaluation, the evaluation of any term containing a failing sub term fails. For example, the expression:

**Example**

```js
console.log([4-2, 1/0, 3*2, 1+9].length);
// 4
```

```go
arr :=int[]{4-2, 1/0, 3*2, 1+9};
fmt.Println(len(arr));
// invalid opeartion division by 0
```

### Benefits of Functional Programming