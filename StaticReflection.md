Static reflection is a mechanism by which an instance of `System.Reflection.MemberInfo` is obtained via an expression which indicates the relevant property, field or method.

In practice, using the static **Reflect** class from the package **CSF.Reflector**, it looks something like this:

```csharp
var propertyInfo =  Reflect.Property<MyClass>(x => x.MyProperty);
```

The code of the expression *is not executed*, rather *it is analysed* to determine which member is referenced.

## Ways to perform static reflection
There are two ways to perform static reflection in the package **CSF.Reflector**. *The recommended way* is to use an instance of `Reflector`, which implements the interface `IStaticallyReflects`. This may be used as a normal constructor-dependency in your implementation logic, provided by dependency injection.

Alternatively you may access the same functionality via the static class `Reflect`.