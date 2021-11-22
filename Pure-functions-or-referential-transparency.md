#What is a Function?

A **function** is a process which takes some input, called **arguments**, and produces some output called a **return value**. Functions may serve the following purposes:

- **Mapping**: Produce some output based on given inputs. A function **maps** input values to output values.
- **Procedures**: A function may be called to perform a sequence of steps. The sequence is known as a procedure, and programming in this style is known as **procedural programming**.

- **I/O**: Some functions exist to communicate with other parts of the system, such as the screen, storage, system logs, or network.

## Mapping
Pure functions are all about mapping. Functions map input arguments to return values, meaning that for each set of inputs, there exists an output. A function will take the inputs and return the corresponding output.

# Pure Functions
A **pure function** is a function which:
- Given the same input, will always return the same output.
- Produces no side effects.

> A dead giveaway that a function is impure is if it makes sense to call it without using its return value. For pure functions, that’s a noop.


## How to deal with side effects in pure functions

A pure function is a function that has no side effects. But if you know anything about programming, you know that side effects are the whole point. Why bother calculating 𝜋 to 100 places if there’s no way anyone can read it? To print it out somewhere, we need to write to a console, or send data to a printer, or something where someone can read it. And, what good is a database if you can’t enter any data into it? We need to read data from input devices, and request information from the network. We can’t do any of it without side effects. 
So how can we even do anything? 
There are two methods for dealing with side effects:
- Dependency injection, or as I call it, chucking the problem over the fence.
- Using an Effect functor, which I think of as extreme procrastination.


### Dependency injection
Dependency injection is our first method for dealing with side effects. 

In this approach, we take any impurities in our code, and shove them into function parameters. Then we can treat them as some other function’s responsibility. 
To explain what I mean, let’s look at some code:

```js
// logSomething :: String -> String
function logSomething(something) {
    const dt = (new Date())toISOString();
    console.log(`${dt}: ${something}`);
    return something;
}
```

Our _logSomething()_ function has two sources of impurity: It creates a **Date()** and it logs to the console. So, not only does it perform IO, it also gives a different result every millisecond that you run it. So, how do you make this function pure? With dependency injection, we take any impurities and make them a function parameter. So instead of taking one parameter, our function will take three:

```js
// logSomething: Date -> Console -> String -> *
function logSomething(d, cnsl, something) {
    const dt = d.toIsoString();
    return cnsl.log(`${dt}: ${something}`);
}
```

Then to call it, we have to explicitly pass in the impure bits ourselves:
```js
const something = "Curiouser and curiouser!"
const d = new Date();
logSomething(d, console, something);
// ⦘ Curiouser and curiouser!
```
Everything that function depends on is right there in the signature. It doesn’t access any global objects like console or Date. It makes everything explicit.

And by making it splicit in the signature, we can now make tests for our function ensuring that it allways returns the same output with the same input.

#### The disadvantage of dependency injection
It is possible to create large, complex applications this way. 
Testing becomes easier, and it makes every function’s dependencies explicit. But it does have some drawbacks. The main one is that you end up with lengthy function signatures like this:
```js
function app(doc, con, ftch, store, config, ga, d, random) {
    // Application code goes here
 }

app(document, console, fetch, store, config, ga, (new Date()), Math.random);
```

This isn’t so bad, except that you then have the issue of parameter drilling. You might need one those parameters in a very low-level function. So you have to thread the parameter down through many layers of function calls.

### Lazy functions
Let’s look at the second method. 
It starts like this: A side effect isn’t a side effect until it actually happens. Sounds cryptic, but let’s try and make that a bit clearer. Consider this code:

```js
// fZero :: () -> Number
function fZero() {
    console.log('Launching nuclear missiles');
    // Code to launch nuclear missiles goes here
    return 0;
}
```

This is clearly impure code. It logs to the console, and it might also start thermonuclear war.
Imagine a scenario where we want to calculate something after missile launch.
We don’t want to mix up our calculations in such a way that they might accidentally launch the missiles. So, what if we wrapped fZero() inside another function that just returned it. Kind of like a safety wrapper.

```js
// fZero :: () -> Number
function fZero() {
    console.log('Launching nuclear missiles');
    // Code to launch nuclear missiles goes here
    return 0;
}

// returnZeroFunc :: () -> (() -> Number)
function returnZeroFunc() {
    return fZero;
}
```

I can run returnZeroFunc() as many times as I want, and so long as I don’t call the return value, I am (theoretically) safe. My code won’t launch any nuclear missiles.

Now, let’s define pure functions a bit more formally. Then we can examine our returnZeroFunc() function in more detail. A function is pure if:

- It has no observable side effects;
- It is referentially transparent. That is, given the same input it always returns the same output.

We can see that our function doesn't have observable side effects as long as we dont call the returning function, so that part is good.
Is it referentially transparent? Well, the way its coded it seems to be:
```js
zeroFunc1 === zeroFunc2; // true
zeroFunc2 === zeroFunc3; // true
```

But it’s not quite pure yet. Our function returnZeroFunc() is referencing a variable outside its scope. To solve that, we can rewrite it this way:

```js
// returnZeroFunc :: () -> (() -> Number)
function returnZeroFunc() {
    function fZero() {
        console.log('Launching nuclear missiles');
        // Code to launch nuclear missiles goes here
        return 0;
    }
    return fZero;
}
```

Our function is now pure.

We can keep playing with our fZero function by for example adding 1 to the result of that function:
```js
// fIncrement :: (() -> Number) -> Number
function fIncrement(f) {
    return f() + 1;
}

fIncrement(fZero);
// ⦘ Launching nuclear missiles
// ￩ 1
```

As we can see we cannot work with numbers, but, we can work with eventual numbers:
```js
// fIncrement :: (() -> Number) -> (() -> Number)
function fIncrement(f) {
    return () => f() + 1;
}

fIncrement(zero);
// ￩ [Function]
```

This is called [**isomorphism**](https://en.wikipedia.org/wiki/Isomorphism). We can always turn a regular number into an eventual number by sticking it in a function. And we can get the eventual number back by calling the function. In other words we have a mapping between numbers and eventual numbers.

Wrapping everything in a function lets us control those effects with precision. We decide exactly when those side effects happen. But, it’s a pain typing those brackets everywhere. And it’s annoying to create new versions of every function.

It would be nice if there was a way to use those ordinary functions with our delayed values. Enter the Effect functor.

### The Effect functor
For our purposes, the Effect functor is nothing more than an object that we stick our delayed function in. So, we’ll stick our fZero function into an Effect object. 

We’ll write a method that will take a regular function, and eventually apply it to our delayed value. And we’ll do it without triggering the effect. We call it map. This is because it creates a mapping between regular functions and Effect functions.

```js
// Effect :: Function -> Effect
function Effect(f) {
    return {
        map(g) {
            return Effect(x => g(f(x)));
        },
        runEffects(x) {
            return f(x);
        }
    }
}
```
We can now do things like:
```js
const double = x => x * 2;
const cube = x => Math.pow(x, 3);
const increment = x => x + 1;
const eight = Effect(fZero)
    .map(increment)
    .map(double)
    .map(cube);

eight.runEffects();
// ⦘ Starting with nothing
// ￩ 8
```
We called this a [_‘functor’_](/SGS-Trainings-Wiki/Functional-Programming-Guide/Functors).
Because Effect is part of the functor club, there are certain things it gets to do. One of those is called the ‘composition rule’.

To put it another way, doing two maps in a row is equivalent to composing the two functions. Which means Effect can do things like this:

```js
const incDoubleCube = x => cube(double(increment(x)));
// If we're using a library like Ramda or lodash/fp we could also write:
// const incDoubleCube = compose(cube, double, increment);
const eight = Effect(fZero).map(incDoubleCube);
```






