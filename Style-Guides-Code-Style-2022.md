<a name="c-sharp-code-style-guide"/>

## Code Style Guide


For .Net projects follow [Framework Design Guidelines](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/) for general cases as close as possible.


<a name="naming"/>

### Naming


You _must_ prefer grammatically correct naming where possible:
```
❌ ActionsController
✔️ ActionController
```

You _must_ prefer plural for collections:
```
❌ var transactionList = new List<Transaction>();
✔️ var transactions = new List<Transaction>();
```

You _must_ prefer standard verbs for standard actions:\
❌ `create`, `delete`, and `edit`\
✔️ `add`, `remove`, and `update`\
You _may_ use non-standard variations if it fits a context. I.e.: `delete` for physical deletion.

You _must_ use `Created` and `Modified` for timestamps instead of `ModifiedAt` or `Updated`.

You _must not_ use more than 3 capital letters in a row:\
❌ `IDBConnector`\
✔️ `IDbConnector`

You _must_ capitalize only the first letter when an acronym contains more than 3 letters:\
❌ `IATACodeManager`\
✔️ `IataCodeManager`

You _must_ name primitive parameters explicitly\
❌ `DoAction(true);`\
✔️ `DoAction(handleExceptions: true);`

You _should_ use Pascal Case for named tuples:\
❌ `(Accommodation accommodation, int id)`\
✔️ `(Accommodation Accommodation, int Id)`

You _should_ call a returning value `result`.


<a name="global-settings"/>

### Formatting


Use 160 characters or less per line.

Try to keep a file no more than 250–300 lines.

_Do not_ use `Async` postfix by default in method names, because most of our methods are asynchronous and the prefix adds extra visual noise:
```csharp
❌ public Task DoSomethingAsync() {}
✔️ public Task DoSomething() {}
```

You _should_ prefer expression syntax over statement body where possible.

You _should_ place an arrow at a new line when using expression syntax:
```csharp
public static int GetValue() 
    => DoSomeCalculation();
```

Use one method per line for fluent-style code:
```csharp
❌ _context.Entities.Where(_ => true)
      .Select(e => e).ToList();  

✔️ _context.Entities.Where(_ => true)
      .Select(e => e)
      .ToList();

✔️ _context.Entities   
      .Where(_ => true)
      .Select(e => e)
      .ToList();
```

You _may_ use shorter names for small scopes, but readability is king.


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


#### Methods

You _must_ use two blank lines to separate methods from each other.

Structure method parts in 3-5 logical lines. Use one blank line to separate them.


#### Local Functions


Local functions _must_ be placed at the end of a method.

Local functions _may_ be placed at an execution order.

Local functions _must_ be indented from a main method end by two blank lines.


<a name="class-structure"/>

### Patterns

You _must_ use nullable refs where possible.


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

