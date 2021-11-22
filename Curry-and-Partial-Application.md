> A curried function is a function that takes multiple arguments one at a time.

Given a function with 3 parameters, the curried version will take one argument and return a function that takes the next argument, which returns a function that takes the third argument. The last function returns the result of applying the function to all of its arguments.

We could for example curry the function 
```js
const add = (a,b,c) => a + b + c
```
into
```js
const add = a => b => c => a + b + c 
```


## What is a partial application?
A partial application is a function which has been applied to some, but not yet all of its arguments. In other words, it’s a function which has some arguments fixed inside its closure scope. A function with some of its parameters fixed is said to be partially applied.

The main difference between partial application and curry is that _partial application can take any number of arguments in any order_ while curry only takes one argument at a time.


An example of partial application could be:
```js
const add = (a,b,c) => a + b + c
const addPartial = (a,b) => c => a + b + c

// And then addPartial can be specialized and use in composition much easier
const add2and4 = addPartial(2,4) // which is now unary


```


## Why do we curry?


> Curried functions are particularly useful in the context of function composition.

When composing functions you have to ensure that a particular function _h_ receives as input the output of the function _g_ when composed. This usually means that in order to properly compose our functions without the need to passing all the data that _h_ needs through _g_ even when non of that may be used in _g_. By currying _h_ we can specialize the function preconfiguring it with the data we need and then composing that unary function with _g_.


Take the trace function as example:

```js
const trace = (label, value) => {
  console.log(`${ label }: ${ value }`);
  return value;
}
```

This function can only be composed by providing it the label and the value:

```js

const add = (a,b) => a + b

trace('result of adding', add(2,3)) 

```

But with the curried version of trace we can compose in a composing pipe with any number of functions.

```js
const pipe = (...fns) => x => fns.reduce((y, f) => f(y), x);
const trace = label => value => {
  console.log(`${ label }: ${ value }`);
  return value;
};
const g = n => n + 1;
const f = n => n * 2;
const h = pipe(
  g,
  trace('after g'),
  f,
  trace('after f'),
);
h(20);
/*
after g: 21
after f: 42
*/
```


> Even outside the context of function composition, currying is certainly a useful abstraction we can use to specialize functions. 

<br/>

For example, a curried version of map() can be specialized to do many different things:

```js
const map = fn => mappable => mappable.map(fn);
const pipe = (...fns) => x => fns.reduce((y, f) => f(y), x);
const log = (...args) => console.log(...args);
const arr = [1, 2, 3, 4];
const isEven = n => n % 2 === 0;
const stripe = n => isEven(n) ? 'dark' : 'light';
const stripeAll = map(stripe);
const striped = stripeAll(arr); 
log(striped);
// => ["light", "dark", "light", "dark"]
const double = n => n * 2;
const doubleAll = map(double);
const doubled = doubleAll(arr);
log(doubled);
// => [2, 4, 6, 8]
```

## The magic spell in js

This is an example implementation of curry in JavaScript.

```js
const curry = (
  f, arr = []
) => (...args) => (
  a => a.length === f.length ?
    f(...a) :
    curry(f, a)
)([...arr, ...args]);
```