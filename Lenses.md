A lens is an accessor for getting/setting a field in a data structure.

Lenses allow us to treat object properties as first-class values, so they can be stored in variables, and passed into and out of functions. Hence we can access or modify our object properties in a composable context.


Due to var assignment tends to break compatibility lenses can become very handy.

```csharp
class Person
{
    public string Name {get;set;}
    public int Age {get;set;}
}

var person = new Person() {name="Peter", Age="25"};

// standard setter is not composable:
person.Name = "David";
```

So a naive implementation of a lens in C# could be:


```csharp
class Lens<TObject, TProperty>
{
    public Func<TObject, TProperty> Get {get; private set;}
    public Action<TObject, TProperty> Set {get; private set;}
    
    public Lens(Func<TObject, TProperty> getter, Action<TObject, TProperty> setter)
    {
        Get = getter;
        Set = setter;
    }
}
```

The **Lens<>** class is a combination of:

a _getter_ function – allowing us to get the value of a property.
a _setter_ function – allowing us to set the value of a property.


Which can be used as follows:

```csharp
// a simple class for which we are going to create lenses for the properties
class Person
{
    public string Name {get;set;}
    public int Age {get;set;}
}

void Main()
{    
    // lens for the Name property
    var name = new Lens<Person,string>(p => p.Name, (p, v) => p.Name = v);

    // lens for the Age property
    var age = new Lens<Person,int>(p => p.Age, (p, v) => p.Age = v);

    var person = new Person {Name = "Peter", Age = 30};

    // use the lenses to get the property values
    name.Get(person).Dump();    // output: Peter
    age.Get(person).Dump();     // output: 30

    // use the lens to set the Name property value
    name.Set(person, "Michael");
    name.Get(person).Dump();    // output: Michael
}
```

But the lens class can be enhanced as desired, by maybe using a factory function that creates for us in a friendlier way the lense for each property instead of having to deal with the instantiation by ourselves.

