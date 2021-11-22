# Object Composition
 
One of the most common mistakes in software development is the tendency to overuse class inheritance. Class inheritance is a code reuse mechanism where instances form is-a relations with base classes. If you’re tempted to model your domain using is-a relations (e.g., _a duck is-a bird_) you’re bound for trouble, because class inheritance is the tightest form of coupling available in object-oriented design, which leads to many common problems, including (among others):

- The fragile base class problem
- The gorilla/banana problem
- The duplication by necessity problem

Class inheritance accomplishes reuse by abstracting a common interface away into a base class that subclasses can inherit from, add to, and override. There are two important parts of abstraction:
- **Generalization** The process of extracting only the shared properties and behaviors that serve the general use case.
- **Specialization** The process of providing the implementation details required to serve the special case.

There are lots of ways to accomplish generalization and specialization in code. Some good alternatives to class inheritance include simple functions, higher order functions, and object composition.

There are some strategies for achieving the object composition that are **not mutually exclusive**.
- **Aggregation**:  An aggregate is an object which contains other objects. Each subobject in an aggregation retains its own reference identity, and could be losslessly destructured from the aggregate. (e.g Arrays, Maps, Sets, Trees)
- **Concatenation**: Concatenation is when an object is formed by adding new properties to an existing object. (e.g. State reducers, functional mixins) 
- **Delegation**: Delegation is when an object forwards or delegates to another object.


# Factory Functions

>A factory function is any function which is not a class or constructor that returns a (presumably new) object. In JavaScript, any function can return an object. When it does so without the new keyword, it’s a factory function.

# Mixins
Functional mixins are composable factory functions which connect together in a pipeline; each function adding some properties or behaviors like workers on an assembly line. Functional mixins don’t depend on or require a base factory or constructor: Simply pass any arbitrary object into a mixin, and an enhanced version of that object will be returned.

## Features
- Data privacy/encapsulation
- Inheriting private state
- Inheriting from multiple sources
- No diamond problem (property collision ambiguity) — last in wins
- No base-class requirement

>Mixins are a form of object composition, where component features get mixed into a composite object so that properties of each mixin become properties of the composite object.

Let's look an example of mixin in JavaScript:

```js
const chocolate = {
  hasChocolate: () => true
};
const caramelSwirl = {
  hasCaramelSwirl: () => true
};
const pecans = {
  hasPecans: () => true
};

const iceCream = {...chocolate, ...caramelSwirl, ...pecans};

console.log(`
  hasChocolate: ${ iceCream.hasChocolate() }
  hasCaramelSwirl: ${ iceCream.hasCaramelSwirl() }
  hasPecans: ${ iceCream.hasPecans() }
`);
```

## So what is a functional mixin?
Functional mixins are composable functions which mix new properties or behaviors with properties from a given object. Functional mixins don’t depend on or require a base factory or constructor: Simply pass any arbitrary object into a mixin, and it will be extended.

Let's look at an example:

```js
const flying = o => {
  let isFlying = false;
  return Object.assign({}, o, {
    fly () {
      isFlying = true;
      return this;
    },
    isFlying: () => isFlying,
    land () {
      isFlying = false;
      return this;
    }
  });
};
const bird = flying({});
console.log( bird.isFlying() ); // false
console.log( bird.fly().isFlying() ); // true


const quacking = quack => o => Object.assign({}, o, {
  quack: () => quack
});
const quacker = quacking('Quack!')({});
console.log( quacker.quack() ); // 'Quack!'

// So we can compose both using our pipe function
const pipe = (...fns) => x => fns.reduce((y, f) => f(y), x);

const createDuck = quack => pipe(
  flying,
  quacking(quack)
)({});

const duck = createDuck('Quack!');
console.log(duck.fly().quack());
```

## When to use functional mixins?

You should always use the simplest possible abstraction to solve the problem you’re working on. Start with a pure function. If you need an object with persistent state, try a factory function. If you need to build more complex objects, try functional mixins.

Here are some good use-cases for functional mixins:
- Application state management, e.g., a Redux store.
- Certain cross-cutting concerns and services, e.g., a centralized logger.
- Composable functional data types, e.g., the JavaScript Array type implements Semigroup, Functor, Foldable. Some algebraic structures can be derived in terms of other algebraic structures, meaning that certain derivations can be composed into a new data type without customization.


# Reference Links
[Factory methods in c#](https://dev.to/gary_woodfine/how-to-use-factory-method-design-pattern-in-c-3ia3)

[Factory functions in JS](https://medium.com/javascript-scene/javascript-factory-functions-with-es6-4d224591a8b1)

[Functional Mixins by Eric Elliot](https://medium.com/javascript-scene/functional-mixins-composing-software-ffb66d5e731c)

[Mixin implementation with C# 8.0](https://docs.microsoft.com/es-es/dotnet/csharp/tutorials/mixins-with-default-interface-methods)