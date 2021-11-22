# what is a higher-order function?
A higher-order function is:

> A higher order function is a function that takes a function as an argument, or returns a function.

## Functions as first-class citizens.
In JavaScript, we have at least three different ways of writing a new function. 

First, we can write a function declaration. For example:
 
```js
function itemise(el) {
    const li = document.createElement('li');
    li.appendChild(el);
    return li;
}
```

We could also write it as a function expression. That might look like so:
```js
const itemise = function(el) {
    const li = document.createElement('li');
    li.appendChild(el);
    return li;
}
```


And then, there’s yet another way to write the same function: As an arrow function:

```js
const itemise = (el) => {
    const li = document.createElement('li');
    li.appendChild(el);
    return li;
}
```

For our purposes, all three functions are essentially the same. But notice that the last two examples assign the function to a variable. It seems like such a small thing. Why not assign a function to a variable? But this is a Big Deal.
Functions in JavaScript are ‘first class’. That is, we can:

- Assign functions to variables.
- Pass functions as arguments to other functions.
- Return functions from other functions.


This means that we can write functions that takes functions as arguments:

```js
// Apply a given function to every item in a NodeList and return an array.
function elListMap(transform, list) {
    // list might be a NodeList, which doesn't have .map(), so we convert
    // it to an array.
    return [...list].map(transform);
}

// Grab all the spans on the page with the class 'for-listing'.
const mySpans = document.querySelectorAll('span.for-listing');

// Wrap each one inside an <li> element. We re-use the
// itemise() function from earlier.
const wrappedList = elListMap(itemise, mySpans);
```
In this example, we pass our itemise function as an argument to the elListMap function. But we can use our elListMap function for more than creating lists. For example, we might use it to add a class to a set of elements.
```js
function addSpinnerClass(el) {
    el.classList.add('spinner');
    return el;
}

// Find all the buttons with class 'loader'
const loadButtons = document.querySelectorAll('button.loader');

// Add the spinner class to all the buttons we found.
elListMap(addSpinnerClass, loadButtons);
```
But what about returning a function from a function? What might that look like?
Let’s start by writing a regular old function. We want to take a list of _li_ elements and wrap them in a _ul_. Not so difficult:

```js
function wrapWithUl(children) {
    const ul = document.createElement('ul');
    return [...children].reduce((listEl, child) => {
        listEl.appendChild(child);
        return listEl;
    }, ul);
}
```
But what about if we later on have a bunch of paragraph elements we want to wrap in a _div_? No problem. We write a function for that too:

```js
function wrapWithDiv(children) {
    const div = document.createElement('div');
    return [...children].reduce((divEl, child) => {
        divEl.appendChild(child);
        return divEl;
    }, div);
}
```
This will work fine. But those two functions are looking mighty similar.
So we could create a function that returns a function. It might look something like this:
```js
function createListWrapperFunction(elementType) {
    // Straight away, we return a function.
    return function wrap(children) {
      // Inside our wrap function, we can 'see' the elementType parameter.
      const parent = document.createElement(elementType);
      return [...children].reduce((parentEl, child) => {
          parentEl.appendChild(child);
          return parentEl;
      }, parent);
    }
}
```

So we can then create wrapWithDiv and wrapWithUl like this:
```js
const wrapWithUl  = createListWrapperFunction('ul');
// Our wrapWithUl() function now 'remembers' that it creates a ul element.

const wrapWithDiv = createListWreapperFunction('div');
// Our wrapWithDiv() function now 'remembers' that it creates a div element.
```
This business where the returned function _‘remembers’_ something has a technical name. We call it a ***closure***.

&nbsp;

## Example in Python

Different languages allow passing functions as first class arguments in different degrees or in varying degrees of elegance. We show here a instance of function passing and composition in Python, which then leads us to the decorator pattern.

Consider these two simple functions

```python
def uppercase_decorator(function):
    def wrapper():
        make_uppercase = function().upper()
        return make_uppercase
    return wrapper


def ascii_decorator(function):
  def toascii():
    res = [] 
    for ele in function(): 
      res.extend(ord(num) for num in ele)
    return res
  return toascii

```

First thign we must admit is the slightly convoluted syntax in order to define a local function inside the main function and then return it, without, of course, actually executing it.

Now we have a small function that will be the one providing some input.

```python
def say_hi():
    return 'hello world'
```

Now that we have defined functions that return functions we can actually compose them. Thes two sentences are analogous and produce the same output.

```python
decorate = uppercase_decorator(say_hi)
asciify = ascii_decorator(decorate)
```

or

```python
asciify = ascii_decorator(uppercase_decorator(say_hi))
```

Notice how this is actually the same as the classic example in books: `f(g(x))`.

Now, one thing that Python has that simplifies this usage is the explicit decorator pattern via attributes:

```python
@uppercase_decorator
def say_hi_U():
    return 'hello there'

@ascii_decorator
def say_hi_A():
    return 'hello there'
```

This produces the same output:

```
> say_hi_U()
'HELLO THERE'
> say_hi_A()
[104, 101, 108, 108, 111, 32, 116, 104, 101, 114, 101]
```

&nbsp;

# What about C#?

One of the novelities of later versions of C# is local functions, which we are going to use for this example here, although pretty much the same could be done with extensions, static method or instance methods elsewhere.

After having seen the js and python snippets above, the below should not prove to be much of a challenge:

```csharp

            static string Upperer(Func<string> f) => f().ToUpperInvariant();

            static Func<string> UppererF(Func<string> f) => f().ToUpperInvariant;


            static string Asciier(Func<string> f) => string.Join(",", f().Select(x => (int)x));

            static string SayHello() => "Hello World of C#";


            var toup = Upperer(SayHello);
            var toascii = Asciier(SayHello);

            // in order to call in this composable style we must use a different 
            // function, declared vs invocable, so please notice the difference above between
            // Upperer and UppererF, their return types are a telltale sign, as well as the lack of
            // parenthesis in the second one.
            // notice again how the below is again the f(g(x)) scheme
            var toall = Asciier(UppererF(SayHello));


            Console.WriteLine(toup);
            Console.WriteLine(toascii);
            Console.WriteLine(toall);

```

Paste that into a console´s `Main` method to see it in action.






# Reference links:
[Higher-Order Functions](https://eloquentjavascript.net/05_higher_order.html): Chapter 5 of Eloquent JavaScript by Marijn Haverbeke.

[Higher Order Functions](https://medium.com/javascript-scene/higher-order-functions-composing-software-5365cf2cbe99): Part of the Composing Sofware series by Eric Elliott.

[Higher-Order Functions in JavaScript](https://www.sitepoint.com/higher-order-functions-javascript/) by M. David Green for Sitepoint.