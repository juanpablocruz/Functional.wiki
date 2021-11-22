# Composing software
Function composition is the process of applying a function to the output of another function. As in maths, where FP finds its roots, the idea is that the result of each function is passed as the argument of the next, and the result of the last one is the result of the whole. The idea is that you write functions that operate on some data, and each function does some processing before handling output to the next function. If you think for a minute, you will realize that the Unix way of pipelining one command's output into another's input is basically the same. And that is soemthing that Powershell can do as well, so you might be doing FP without even knowing it.

Every time you write code like this, you’re composing functions:

```js
const g = n => n + 1;
const f = n => n * 2;
const doStuff = x => {
  const afterG = g(x);
  const afterF = f(afterG);
  return afterF;
};
doStuff(20); // 42
```

> If you’re chaining, you’re composing. There could be some debate as to whether method chaining is akin to [train wrecks](https://wiki.c2.com/?TrainWreck), but we'll duel over that at some other time.


When you compose functions intentionally, you’ll do it better.

Composing functions intentionally, we can improve our doStuff() function to a simple one-liner:

```js
const g = n => n + 1;
const f = n => n * 2;
const doStuffBetter = x => f(g(x));
doStuffBetter(20); // 42
```

&nbsp;


## Debugging
A common objection to this form is that it’s harder to debug, although this leads us direcly into TDD territory; if you have proper code coverage and your composable functions have the right tests covering both normal functionality and edge cases, you should be reassured enough to compose safely with them afterwards. 

For example, how would we write this using function composition?

```js
const doStuff = x => {
  const afterG = g(x);
  console.log(`after g: ${ afterG }`);
  const afterF = f(afterG);
  console.log(`after f: ${ afterF }`);
  return afterF;
};
doStuff(20); // =>
/*
"after g: 21"
"after f: 42"
*/
```

First, let’s abstract that “after f”, “after g” logging into a little utility called trace():
```js
const trace = label => value => {
  console.log(`${ label }: ${ value }`);
  return value;
};
```
Now we can use it like this:
```js
const doStuff = x => {
  const afterG = g(x);
  trace('after g')(afterG);
  const afterF = f(afterG);
  trace('after f')(afterF);
  return afterF;
};
doStuff(20); // =>
/*
"after g: 21"
"after f: 42"
*/
```


The example above, however, is not in proper FP style and would get you kicked out of the FP disco. because we are mixing side effects with "pure" computation. Don't worry if things do not seem to click in, it'll make more sense when we come to see functions as first-class citizens and other concepts later on.

## Pipe and Compose
We can write our own functions in order to make composition easier:
```js
// pipe(...fns: [...Function]) => x => y
const pipe = (...fns) => x => fns.reduce((y, f) => f(y), x);
```
And then we can do:
```js
const doStuffBetter = pipe(
  g,
  trace('after g'),
  f,
  trace('after f')
);
doStuffBetter(20); // =>
/*
"after g: 21"
"after f: 42"
*/
```
_pipe()_ creates a pipeline of functions, passing the output of one function to the input of another. 
When you use pipe() (and its twin, _compose()_) you don't need intermediary variables. Writing functions without mention of the arguments is called **point-free style**. 

To do it, you'll call a function that returns the new function, rather than declaring the function explicitly. That means you won't need the function keyword or the arrow syntax (=>).

Point-free style can be taken too far, but a little bit here and there, like salt or spices, is great because those intermediary variables add unnecessary complexity to your functions.

# Benefits of point-free style:
There are several benefits to reduced complexity:

## Working Memory

The average human brain has only a few shared resources for discrete quanta in working memory, and each variable potentially consumes one of those quanta. As you add more variables, our ability to accurately recall the meaning of each variable is diminished. Working memory models typically involve 4–7 discrete quanta. Above those numbers, error rates dramatically increase.

Using the pipe form, we eliminated 3 variables — freeing up almost half of our available working memory for other things. That reduces our cognitive load significantly. Software developers tend to be better at chunking data into working memory than the average person, but not so much more as to weaken the importance of conservation.

## Signal to Noise Ratio
Concise code also improves the signal-to-noise ratio of your code. It’s like listening to a radio — when the radio is not tuned properly to the station, you get a lot of interfering noise, and it’s harder to hear the music. When you tune it to the correct station, the noise goes away, and you get a stronger musical signal.

Code is the same way. More concise code expression leads to enhanced comprehension. Some code gives us useful information, and some code just takes up space. If you can reduce the amount of code you use without reducing the meaning that gets transmitted, you’ll make the code easier to parse and understand for other people who need to read it.

## Surface Area for Bugs
Take a look at the before and after functions. It looks like the function went on a diet and lost a ton of weight. That’s important because extra code means extra surface area for bugs to hide in, which means more bugs will hide in it.


> Less code = less surface area for bugs = fewer bugs.


# Object composition

> “Favor object composition over class inheritance” the Gang of Four, “Design Patterns: Elements of Reusable Object Oriented Software”

These are primitives:
```js
const firstName = 'Claude';
const lastName = 'Debussy';
```


There is even a [code smell dedicated to primitives](https://refactoring.guru/smells/primitive-obsession).

And this is a composite:
```js
const fullName = {
  firstName,
  lastName
};
```

Likewise, all Arrays, Sets, Maps, WeakMaps, TypedArrays, etc… are composite datatypes. Any time you build any non-primitive data structure, you’re performing some kind of object composition.

Class inheritance is just one kind of composite object construction. All classes produce composite objects, but not all composite objects are produced by classes or class inheritance. “Favor object composition over class inheritance” means that you should form composite objects from small component parts, rather than inheriting all properties from an ancestor in a class hierarchy. The latter causes a large variety of well-known problems in object oriented design:

- **The tight coupling problem**: Because child classes are dependent on the implementation of the parent class, class inheritance is the tightest coupling available in object oriented design.

- **The fragile base class problem**: Due to tight coupling, changes to the base class can potentially break a large number of descendant classes — potentially in code managed by third parties. The author could break code they’re not aware of.

- **The inflexible hierarchy problem**: With single ancestor taxonomies, given enough time and evolution, all class taxonomies are eventually wrong for new use-cases.

- **The duplication by necessity problem**: Due to inflexible hierarchies, new use cases are often implemented by duplication, rather than extension, leading to similar classes which are unexpectedly divergent. Once duplication sets in, it’s not obvious which class new classes should descend from, or why.

- **The gorilla/banana problem**: “…the problem with object-oriented languages is they’ve got all this implicit environment that they carry around with them. You wanted a banana but what you got was a gorilla holding the banana and the entire jungle.” ~ Joe Armstrong, “Coders at Work”

The most common form of object composition in JavaScript is known as object concatenation (aka [mixin composition](/SGS-Trainings-Wiki/Functional-Programming-Guide/Object-composition)). It works like ice-cream. You start with an object (like vanilla ice-cream), and then mix in the features you want. Add some nuts, caramel, chocolate swirl, and you wind up with nutty caramel chocolate swirl ice cream.

Building composites with class inheritance:
```js
class Foo {
  constructor () {
    this.a = 'a'
  }
}
class Bar extends Foo {
  constructor (options) {
    super(options);
    this.b = 'b'
  }
}
const myBar = new Bar(); // {a: 'a', b: 'b'}
```

Building composites with mixin composition:
```js
const a = {
  a: 'a'
};
const b = {
  b: 'b'
};
const c = {...a, ...b}; // {a: 'a', b: 'b'}
```








