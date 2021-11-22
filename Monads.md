[[_TOC_]]

> “Once you understand monads, you immediately become incapable of explaining them to anyone else” Lady Monadgreen’s curse ~ Gilad Bracha (used famously by Douglas Crockford)

<br>

# What is a monad?

A monad is a design pattern that allows structuring programs generically while automating away boilerplate code needed by the program logic. Monads achieve this by providing their own data type (a particular type for each type of monad), which represents a specific form of computation, along with one procedure to wrap values of any basic type within the monad (yielding a monadic value) and another to compose functions that output monadic values (called monadic functions).

This allows monads to simplify a wide range of problems, like handling potential undefined values (with the Maybe monad), or keeping values within a flexible, well-formed list (using the List monad). With a monad, a programmer can turn a complicated sequence of functions into a succinct pipeline that abstracts away auxiliary data management, control flow, or side-effects.


> A monad is a way of composing functions that require context in addition to the return value, such as computation, branching, or I/O. 


# How are monads parts?

Monads type lift, flatten and map so that the types line up for lifting functions _a => M(b)_, making them composable. 
It's a mapping from some type _a_ to some type _b_ along with some computational context, hidden in the implementation details of lift, flatten, and map:
- Functions map: _a => b_
- Functors map with context: _Functor(a) => Functor(b)_
- Monads flatten and map with context: _Monad(Monad(a)) => Monad(b)_

But what do _“flatten”_ and _“map”_ and _“context”_ mean?

- **Map** means, “apply a function to an a and return a b". Given some input, return some output.
i.e.:  ``[1,2,3].Map(add2) // will produce [3,4,5]``

- **Context** is the computational detail of the monad’s composition (including lift, flatten, and map). The Functor/Monad API and its workings supply the context which allows you to compose the monad with the rest of the application. The point of functors and monads is to abstract that context away so we don’t have to worry about it while we’re composing things. Mapping inside the context means that you apply a function from a => b to the value inside the context, and return a new value b wrapped inside the same kind of context. 
_Observables on the left? Observables on the right: Observable(a) => Observable(b)._
_Arrays on the left side? Arrays on the right side: Array(a) => Array(b)._

  (1) i.e.: The context in an IO monad for example will be the filesystem or the stdio from where to write or read. Abstracting it the rest of the program allowing you to map inside that world without the need of dealing with it.
 
  (2) i.e.: The context in a Maybe monad will be the state about the value being or not defined.


- **Type lift** means to lift a type into a context, blessing the value with an API that you can use to compute from that value, trigger contextual computations, etc… 
a => F(a) (Monads are a kind of functor).
i.e.: 
```js 
const lifted = [1] // will lift 1 to an array with that element inside 
```

```csharp
Just(3) // will lift 3 to a Maybe monad
```

- **Flatten** means unwrap the value from the context. F(a) => a.
i.e. : `` [1,2].reduce((acc, i) => acc + i) // will unwrap the value by aggregating them with addition  `` 

#Examples
## Example Array monad:
```js
const x = 20;             // Some data of type `a`
const f = n => n * 2;     // A function from `a` to `b`
const arr = Array.of(x);  // The type lift.
// JS has type lift sugar for arrays: [x]
// .map() applies the function f to the value x
// in the context of the array.
const result = arr.map(f); // [40]
```
In this case, _Array_ is the context, and _x_ is the value we're mapping over.


## Example Writer Monad:

This example implements a Writer monad in JavaScript. 
First, an array (with nested tails) allows constructing the Writer type as a linked list. The underlying output value will live in position 0 of the array, and position 1 will implicitly hold a chain of auxiliary notes:
```js
const writer = [value, []];

// Defining unit is also very simple:
const unit = value => [value, []];
```
Only unit is needed to define simple functions that output Writer objects with debugging notes:

```js
const squared = x => [x * x, [`${x} was squared.`]];
const halved = x => [x / 2, [`${x} was halved.`]];
```

A true monad still requires bind, but for Writer, this amounts simply to appending a function's output to the monad's linked list:
```js
const bind = (writer, transform) => {
    const [value, log] = writer;
    const [result, updates] = transform(value);
    return [result, log.concat(updates)];
};
```
The sample functions can now be chained together using bind, but defining a version of monadic composition (called pipelog here) allows applying these functions even more succinctly:
```js
const pipelog = (writer, ...transforms) =>
    transforms.reduce(bind, writer);
```

The final result is a clean separation of concerns between stepping through computations and logging them to audit later:

```js
pipelog(unit(4), squared, halved);
// Resulting writer object = [8, ['4 was squared.', '16 was halved.']]
```

## Example C# Maybe

The Maybe monad is a really useful one that can be used to abstract the existance or not of a value from the code itself. It allows us to create our chain of opperations without the need to worry about the value existance in any of the steps of the chain.

We can do this by only defining the ___Map___ method in the "existing" case (usually called ___Just___) and passing through in the case of not existing or undefined case (usually referenced as ___Nothing___). 

This a simple example implementation of Maybe in C#, for a much useful with much more functionality and more in depth implementation check the one implemented in FunK library.


 ```csharp

// These are some type lift helpers
public static Maybe<T> Just<T>(T value) => new Maybe.Just<T>(value);

public static Maybe.Nothing Nothing => Maybe.Nothing.Default;


public struct Maybe<T> : IEquatable<Maybe.Nothing>, IEquatable<Maybe<T>>
{
    private readonly T value;
    private readonly bool isJust;

    private Maybe(T value)
    {
        if (value == null)
            throw new ArgumentNullException();

        this.isJust = true;
        this.value = value;
    }

    public R Match<R>(Func<R> Nothing, Func<T, R> Just)
      => isJust ? Just(value) : Nothing();
}
```
We can then define our Just and Nothing types as:
```csharp
namespace Maybe
{
    public struct Nothing
    {
        internal static readonly Nothing Default = new Nothing();
    }

    public struct Just<T>
    {
        internal T Value { get; }
        internal Just(T value)
        {
            if (value == null)
            {
                throw new ArgumentNullException(nameof(value), "Cannot wrap a null value in a 'Just'; use 'Nothing' instead");
            }
            Value = value;
        }
    }
}
```
And then we just define how can we map with Maybe:
```csharp
public class MaybeExtensions
{
    public static Maybe<R> Map<T, R> (this Maybe.Nothing _, Func<T, R> f)
       => Nothing;

    public static Maybe<R> Map<T, R> (this Maybe.Just<T> some, Func<T, R> f)
       => Just(f(some.Value));

    public static Maybe<R> Map<T, R> (this Maybe<T> optT, Func<T, R> f)
       => optT.Match(
          () => Nothing,
          (t) => Just(f(t))
        );
}
```

Here we can compose with Maybe without worrying about it holding an undefined value and with a method to flat (or unwrap) its inner value with Match.

```csharp
Maybe<int> add3IfGreaterThan5 = (int a) => a > 5 ? Just(a + 3) : Nothing();
int mult3 = (int a) => a * 3;

pipe(add3IfGreaterThan5, mult3)(2); // Nothing
pipe(add3IfGreaterThan5, mult3)(6); // Just(33)
```