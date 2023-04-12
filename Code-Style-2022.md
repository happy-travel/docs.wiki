# Code Style Guide


For .Net projects follow [Framework Design Guidelines](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/) for general cases as close as possible.

⚠️ This is the second edition of the code style. The first one is [here](https://github.com/happy-travel/docs/wiki/Style-Guides-%5C-Code-Styles).


<a name="naming"/>

### Naming


* You _must_ prefer grammatically correct naming where possible:
```
❌ ActionsController
✔️ ActionController
```

* Prefer nouns for class, property, field, and variable names.\
Boolean values are exceptions, use affirmative or interrogative forms (if the assume yes as an answer) for them:
```csharp


❌ var active = false;
✔️ var isActive = false;
```

* Prefer verbs in an infinitive for method names:
```csharp
❌ var active = HasActiveState();
✔️ var isActive = GetState();
```

* You _must_ prefer plural for collections:
```csharp
❌ var transactionList = new List<Transaction>();
✔️ var transactions = new List<Transaction>();
```

* You _must_ use quantifiers for countable variables:
```csharp
✔️ var bytes = byte[];
✔️ var byteCount = 0;
❌ var bytes = 0;
```

* You _must_ use plural for settings containers:\
❌ `SomeOption`, `SomeSetting`\
✔️ `SomeOptions`, `SomeSettings`

* You _must_ pluralize Enum names:\
```csharp
❌ public enum Rating { }
✔️ public enum Ratings { }
```

* You _must_ prefer standard verbs for standard actions:\
❌ `create`, `delete`, and `edit`\
✔️ `add`, `remove`, and `update`\
You _may_ use non-standard variations if it fits a context. I.e.: `delete` for physical deletion.

* You _must_ use `Created` and `Modified` for timestamps instead of `ModifiedAt` or `Updated`.

* You _must not_ use more than 3 capital letters in a row:\
❌ `IDBConnector`\
✔️ `IDbConnector`

* You _must_ capitalize only the first letter when an acronym contains more than 3 letters:\
❌ `IATACodeManager`\
✔️ `IataCodeManager`

* You _must_ name primitive parameters explicitly:\
❌ `DoAction(true);`\
✔️ `DoAction(handleExceptions: true);`

* You _must_ prefer explicit method names instead of flags for public parameters:\
❌ `ModifyFeature(state: false)`\
✔️ `DisableFeature()`

* _Do not_ use `Async` postfix by default in names, because most of our code is asynchronous and the postfix adds extra layer of visual noise:
```csharp
❌ public Task DoSomethingAsync() {}
✔️ public Task DoSomething() {}
```

* You _should_ use Pascal Case for named tuples:\
❌ `(Accommodation accommodation, int id)`\
✔️ `(Accommodation Accommodation, int Id)`

* You _should_ call a returning value `result`.

* You _should_ prefer verbal operators over logical where possible:\
```csharp
⭕ if (value != null) {}
✔️ if (value is not null) {}
```


### Arguments

* You _should_ use **IReadOnlyCollection** as an argument in methods, and _refactor methods when changing_:\
❌ `AddToRole(string[] roleNames, string userEmail)`\
✔️ `AddToRole(IReadOnlyCollection<string> roleNames, string userEmail)

* You should get rid of **ICollection**, and where it is not possible - cast it following way:
 `var readOnlyCollection = collection as IReadOnlyCollection<T> ?? collection.ToArray();`


### Types 

* You _should_ use **Record** instead of **struct**, and use `required properties` when needed.


#### Comments

* Use comments only to add context or explain choices that cannot be expressed through thoughtful naming, structure or the context of operations.

* Comments are always complete sentences. Use them, but don’t abuse them—remember to make comments meaningful. For example, a comment like this doesn’t add much:

% Add two numbers (x and y) together.
function z = adder(x,y)
z = x+y;
end
You can tailor comments for specific audience members. Frequently, they’re targeted at other developers to keep track of tasks and decisions. Be specific—describe the problem, what needs to be done,
 and who is responsible for addressing it, e.g.:

```
❌ This is a bad TODO comment:
% TODO: make it work.
```

```
✔️ This is a good TODO comment:
% TODO: (@Fedya) implement 2-step predictor-corrector integrator for
% stability. Shocks develop when using Adams-Bashforth integration.
```

* Write comments from capital letter, with whitespace between slashes and a comment body:\
`// Comment body`

* For TODOs use:\
`// TODO: Comment body, {ticket url}`

* You _must_ use `ticket urls` for every todo item, you aren't planning to finish inside a current PR.


#### C# Solutions

* Keep following rules when name

    * Assemblies: `<CompanyName>.<SolutionName>.<ProjectName>`\
_Example:_ `HappyTravel.Edo.Api`

    * Projects: `<SolutionName>.<ProjectName>`

    * Namespaces: `<SolutionName>.<ProjectName>`

* A project name _must_ ends on `Api`, if it contains API endpoints.

* A project name _must_ ends on `Client`, if it contains an implementation of any API.

* If a project contains separate DB-related logic, it usually calls `Data`.


<a name="formatting"/>

### Formatting


* You _must_ use file-scoped namespaces.

* Use 160 characters or less per line.

* Try to keep a file no more than 250–300 lines.

* Use 4 spaces to indent vertically:\
```csharp
❌ 
return condition == true
       ? result1
       : result2;

❌ 
return condition == true
                 ? result1
                 : result2;

✔️ 
return condition == true
    ? result1
    : result2;
```

* You _should_ prefer expression syntax over statement body where possible.

* You _should_ place an arrow at a new line when using expression syntax:
```csharp
public static int GetValue() 
    => DoSomeCalculation();
```

* Use one method per line for fluent-style code:
```csharp
❌ _context.Entities.Where(_ => true)
    .Select(e => e).ToList();  

⭕ _context.Entities.Where(_ => true)
    .Select(e => e)
    .ToList();

✔️ _context.Entities   
    .Where(_ => true)
    .Select(e => e)
    .ToList();
```

* You _may_ use shorter names for small scopes, but readability is king.


#### Nested Code


* _Do not_ use braces in a statement if code block contains exact one line:\
```csharp
❌ 
if (condition is true)
{
    DoAction();
}

✔️ 
if (condition is true)
    DoAction();
```

* _Always_ use braces, if a branch contains more than one line.

* You _must_ use braces for all branches, if one of them requires braces:\
```csharp
❌
if (condition is true)
    DoAction();
else
{
    DoAnother();
}

✔️
if (condition is true)
    DoAction();
else
    DoAnother();
```


#### Ternary Operators


* _Split_ conditions by three lines when use ternary operator:\
```csharp
❌ return x != y ? Result.Failure("Variable missmatch") : Result.Success();

✔️ return x != y
    ? Result.Failure("Variable missmatch")
    : Result.Success();
```

* _Do not_ inline ternary operators when combine with other expressions:\
```csharp
❌ $"{(resortFeeTax.included ? "included" : "not included")}. {resortFeeTax.comment}";

✔️ var literal = resortFeeTax.included ? "included" : "not included";
    $"{literal}. {resortFeeTax.comment}";
```

* _Do not_ chain ternary operators one after another.


<a name="file-structure"/>

### File Structure


#### Structs

❗ _Do not_ inline public structs inside public structs, because that causes Swagger exceptions.


#### Classes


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


* All classes except nested ones _must_ be placed at a separate files.

* Nested classes allowed only for ad-hoc purposes. I.e. a complex property:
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


* You _must_ keep scopes of a class in order from public, to internal, to protected, and to private.

* Scope modifiers _must_ be specified:
```csharp
❌ bool Method() {}

✔️ private bool Method() {}
```

* Elements within one scope _should_ be sorted in alphabetical order.


#### Methods

* You _must_ use two blank lines to separate methods from each other.

* Structure method parts in 3-5 logical lines. Use one blank line to separate them.


#### Local Functions


* Local functions _must_ be placed at the end of a method.

* Local functions _may_ be placed at an execution order.

* Local functions _must_ be indented from a main method end by two blank lines.


<a name="patterns"/>

### Patterns


* Methods _must not_ affect variables outside of their scopes (except local functions):\
```csharp
❌ 
bool value;

void SomeFunc() 
{ 
    value = true;
}
```

* You _must_ use nullable refs where possible.

* _Prefer_ lists over arrays.

* DO NOT cast types implicitly if there are other options to do achieve the same result:
```csharp
❌ public static implicit operator CachedClass(Class cls)
       => new(...);

   public static implicit operator Class(CachedClass cls)
       => new(...);
```


#### Exceptions

* You _must_ always leave a comment, when swallow an exception.

* Extension methods _must_ throw exceptions when input parameters are `null`.


#### Enums

* Keep in mind what Enums may deserialize to default values, and add `0` to them as a neutral member:\
```csharp
public enum Ratings
{
    NotRated = 0,
    OneStar = 1,
    TwoStars= 2,
    ...
}
```


#### C# Functional Extensions


* You _should_ return a result instead of `Result.Success(result)` where possible:\
```csharp
❌ Result<MoneyAmount> GetServicePrice(BookingDetails booking)
    => Result.Success(new MoneyAmount(booking.TotalPrice, booking.Currency));

✔️ Result<MoneyAmount> GetServicePrice(BookingDetails booking)
    => new MoneyAmount(booking.TotalPrice, booking.Currency);
```

