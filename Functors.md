> A functor data type is something you can map over.

It’s a container which has an interface which can be used to apply a function to the values inside it. When you see a functor, you should think “mappable”. Functor types are typically represented as an object with a .map() method that maps from inputs to outputs while preserving structure. In practice, “preserving structure” means that the return value is the same type of functor.

In Haskell, the functor type is defined as:
```haskell
fmap :: (a -> b) -> f a -> f b
```
Given a function that takes an a and returns a b and a functor with zero or more as inside it: fmap returns a box with zero or more bs inside it. The f a and f b bits can be read as “a functor of a” and “a functor of b”, meaning f a has as inside the box, and f b has bs inside the box.

## Functor laws
Categories have two important properties:

- Identity
- Composition

Since a functor is a mapping between categories, functors must respect identity and composition. Together, they’re known as the functor laws.

###Identity

If you pass the identity function (x => x) into f.map(), where f is any functor, the result should be equivalent to (have the same meaning as) f:
```js
const f = [1, 2, 3];
f.map(x => x); // [1, 2, 3]
```

###Composition

Functors must obey the composition law: F.map(x => f(g(x))) is equivalent to F.map(g).map(f).


## Example of Functor

```js
const Identity = value => ({
  map: fn => Identity(fn(value))
});
```

This is as simple as it can get with functors. Its just a container with a method that receives a function that works on the value contained in the Identity type and returns the transformed value inside another Identity container.

But ofcourse we can add as much complexity as we want to that code, as long as we provide that map functionality we will have a functor no matter how much extra fanciness we add:

```js
const Identity = value => ({
  map: fn => Identity(fn(value)),
  valueOf: () => value,
  toString: () => `Identity(${value})`,
  [Symbol.iterator]: function* () {
    yield value;
  },
  constructor: Identity
});

Object.assign(Identity, {
  toString: () => 'Identity',
  is: x => typeof x.map === 'function'
});

```

## Why Functors?
Functors are great for lots of reasons. Most importantly, they’re an abstraction that you can use to implement lots of useful things in a way that works with any data type. For instance, what if you want to kick off a chain of operations, but only if the value inside the functor is not undefined or null?

```js
// Create the predicate
const exists = x => (x.valueOf() !== undefined && x.valueOf() !== null);
const ifExists = x => ({
  map: fn => exists(x) ? x.map(fn) : x
});
const add1 = n => n + 1;
const double = n => n * 2;
// Nothing happens...
ifExists(Identity(undefined)).map(trace);
// Still nothing...
ifExists(Identity(null)).map(trace);
// 42
ifExists(Identity(20))
  .map(add1)
  .map(double)
  .map(trace)
;
```