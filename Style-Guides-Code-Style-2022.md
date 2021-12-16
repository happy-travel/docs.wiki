<a name="c-sharp-code-style-guide"/>

## Code Style Guide


For .Net projects follow [Framework Design Guidelines](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/) for general cases as close as possible.


<a name="class-structure"/>

### Class Structure


All classes except nested ones _must_ be placed at a separate files.

Nested classes allowed only for ad-hoc purposes. I.e. a complex property:
```csharp
public class Data
{
    public ErrorDetails Error { get; set; }


    public class ErrorDetails
    {
        public int Code { get; set; }
        public string Message { get; set; }
    }
}
```


#### Scopes


You _must_ keep scopes of a class in order from public, to internal, to protected, and to private.

Scope modifiers _must_ be specified:
```csharp
❌ bool Method() {}

✔️ private bool Method() {}
```

Elements within one scope _should_ be sorted in alphabetical order.


#### Local Functions


Local functions _must_ be placed at the end of a method.

Local functions _may_ be placed at an execution order.


## Dump

2.1.6 Class structure:
| Class |
| ------------- |
| Constructors |
| Delegates |
| Methods and properties |
| Constants |
| Static fields and properties |
| Instance-level fields and properties |

\
_Example:_
```csharp
public class Class
{
    public Class(object dependency)
    {
        _dependency = dependency;
    }

    
    public object MethodA()
    {
        var result = BuildObject();
        return result;
    }

    
    public string MethodB()
        => Constant;


    private object BuildObject()
    {
        DoB();
        DoA();

        return new();


        bool DoB() {}

        bool DoA() {}
    }


    public const string Constant = "Constant";


    private readonly object _dependency;
}
```

