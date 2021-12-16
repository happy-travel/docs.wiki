# Style Guides

##### Table of Contents
* [Guidelines](#guidelines)
    - [Repository](#repository)
    - [C# Solutions](#c-sharp-solutions)
    - [Git Branches](#git-branches)
    - [REST Resources](#rest-resources)
* [C# Code Style Guide](#c-sharp-code-style-guide)
    - [Class Structure](#class-structure)
    - [General](#general)
    - [Behavior](#behavior)
        + [C# Functional Extensions](#c-sharp-functional-extensions)
    - [Statements](#statements)
    - [Enums](#enums)


<a name="guidelines"/>

## 1. Guidelines


<a name="repository"/>

### 1.1 Repository 

1.1.1 Web services _must_ be named after castles from [this article](https://en.wikipedia.org/wiki/Japan's_Top_100_Castles).\
_Example:_ [kanazawa](https://github.com/happy-travel/kanazawa)

1.1.2 Libraries _may_ be named after their role.\
_Examples:_ [data-formatters](https://github.com/happy-travel/data-formatters), or [diplomat](https://github.com/happy-travel/diplomat)

1.1.3 Connector implementation names _must_ start with supplier name and end with `-connector` postfix. 
_Examples:_ [netstorming-connector](https://github.com/happy-travel/netstorming-connector)


<a name="c-sharp-solutions"/>

### 1.2 C# Solutions

1.2.1 Keep following rules when name

- Assemblies:
```
HappyTravel.<SolutionName>.<ProjectName>
```
_Example:_ `HappyTravel.Edo.Api`

- Projects:
```
<SolutionName>.<ProjectName>
```

- Namespaces:
```
<SolutionName>.<ProjectName>
```

1.2.2 A project _must_ end on `Api`, if it contains API endpoints

1.2.3 A project _must_ end on `Client`, if if it contains an implementation of any API (i.e. a supplier one)

1.2.4 If a project contains separate DB-related logic, it usually calls `Data`


<a name="git-branches"/>

### 1.3 Git Branches

1.3.1 Use following prefixes when name branches

|Prefix   |Description                                         |
|---------|----------------------------------------------------|
|feature  |Tasks from tickets                                  |
|bugfix   |Bug fixes from tickets                              |
|hotfix   |Hot fixes of builds, may not have a coupled ticket  |
|technical|Infrastructural tasks, may not have a coupled ticket|

_Pattern:_ `{prefix}/{TICKET-NUMBER}_{PascalCaseShortDescription}`

_Example:_ `feature/NIJO-88_ImplementBasicPaymentApi`


<a name="rest-resources"/>

### 1.4 REST Resources


Follow [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines) for common scenarios as close as possible.

1.4.1 General naming rules are available by this [link](https://restfulapi.net/resource-naming/)

1.4.2.1 Use resource names in front of variable parameters. If the value is a resource ID, the ID part should be omitted

:x: `root/:resourceId/action`\
:x: `root/resource-ids/:resourceId/action`\
:white_check_mark: `root/resources/:resourceId/action`

1.4.2.2 When an action match with a HTTP verb, a path must not ends with the action name

:x: `GET root/resources/:resourceId/get`\
:x: `GET root/resources/:resourceId/get-resource`\
:white_check_mark: `GET root/resources/:resourceId/`\
:white_check_mark: `GET root/resources/:resourceId/check-out`

1.4.2.3 Pass values by query parameters for GET methods when a resource doesn’t have IDs

:x: `root/resources/action/:value1/:value2`\
:x: `root/resources/action/param1/:value1/param2/:value2`\
:white_check_mark: `root/resources/action?param1=:value1&param2=:value2`

1.4.2.4 Use an iteration of a singular parameter name to pass a list by query parameters

:x: `root/resources/action?params=:value1,:value2`\
:x: `root/resources/action?params=:value1&params=:value2`\
:white_check_mark: `root/resources/action?param=:value1&param=:value2`


<a name="c-sharp-code-style-guide"/>

## 2. C# Code Style Guide

Follow [Framework Design Guidelines](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/) for common scenarios as close as possible.


<a name="class-structure"/>

### 2.1 Class Structure

2.1.1 You _must_ keep elements of a class in order from public, to internal, to protected, and to private

2.1.2 Elements within the scope (methods, properties etc..) _should_ be sorted in alphabetical order

2.1.3 Scope modifiers _must_ be specified
```csharp
// Bad
bool Method() {}

// Good
private Method() {}
```

2.1.4 Local functions _may_ be placed at an execution order

2.1.5 Local functions _must_ be placed at the end of a method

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

2.1.7 All classes except nested ones _should_ be placed at a separate files

2.1.8 You should prefer grammatically correct naming, like `ActionController` instead of `ActionsController` where possible

2.1.9 Use plural for collections: `transactions` is better than `transactionList`

2.1.10 Prefer standard verbs for standard actions\
:white_check_mark: `add`, `remove`, and `update`\
:x: `create`, `delete`, and `edit`\
You may use non-standard variations if fits a context. I.e.: `delete` for physical deletion. 


<a name="general"/>

### 2.2 General

> _This paragraph contains general suggestions about code structure._

2.2.1 You _should_ call a returning value as `result`

2.2.2 Use nullable refs where possible

2.2.3 Use one blank line to separate method logical parts

2.2.4 Use two blank lines to separate methods from each other

2.2.5 Use 160 characters or less per line

2.2.6 Try to keep a class no more than 250–300 lines 

2.2.7 Use one method per line for fluent-style code
```csharp
// Bad
_context.Entities.Where(_ => true)
    .Select(e => e).ToList();
  
// ok
_context.Entities.Where(_ => true)
    .Select(e => e)
    .ToList();

// Good
_context.Entities   
    .Where(_ => true)
    .Select(e => e)
    .ToList();
```

2.2.8 Place an arrow at a new line when using expression syntax
```csharp
public static int GetValue() 
    => DoSomeCalculation();
```

2.2.9 Prefer expression syntax over statement body where possible

2.2.10 You _may_ use shorter names for small scopes, but keep readability first

2.2.11 Do not use `Async` postfix by default in method names, because most of our methods are asynchronous and the prefix adds extra visual noise

2.2.12 Use `Created` and `Modified` for timestamps instead of `ModifiedAt` or `Updated` 

2.2.13 Do not use more than 3 capital letters in a row\
:x: `IDBConnector`\
:white_check_mark: `IDbConnector`

2.2.14 If an acronym contains more than 3 letters, one must capitalize only the first letter\
:x: `IATACodeManager`\
:white_check_mark: `IataCodeManager`

2.2.15 Use Pascal Case for named tuples\
:x: `(Accommodation accommodation, int id)`\
:white_check_mark: `(Accommodation Accommodation, int Id)`

2.2.16 Name primitive parameters explicitly\
:x: `DoAction(true);`\
:white_check_mark: `DoAction(handleExceptions: true);`

2.2.17 Use plural for settings' containers:\
:x: `SomeOption`, `SomeSetting`\
:white_check_mark: `SomeOptions`, `SomeSettings`

2.2.18 Write comments from capital letter, with whitespace between slashes and a comment body:\
`// Comment body`

2.2.19 For todos use:\
`// TODO: Comment body, {ticket url}`

Use _ticket urls_ for every todo item, you plan to make outside a current PR.

2.2.20 Prefer explicit method names instead of flags in public parameters:\
:x: `ModifyFeature(state: false)`\
:white_check_mark: `DisableFeature()`

2.2.21 Use 4 spaces to indent vertically:\
```csharp
// Bad
return condition == true
       ? result1
       : result2
```

```csharp
// Bad
return condition == true
                 ? result1
                 : result2
```

```csharp
// Good
return condition == true
    ? result1
    : result2
```


<a name="behavior"/>

### 2.3 Behavior


### 2.3.1 General Behavior

> _This paragraph contains rules about how to work with complex code patterns, which affects code execution flows and behavior._

2.3.1.1 Methods _must not_ affect on variables from an outer scope (except local functions)
```csharp
// Bad
bool value;

void SomeFunc() 
{ 
    value = true 
}
```

2.3.1.2 _Always_ leave a comment, when swallow an exception

2.3.1.3 Extension methods _must_ throw errors when input parameters are `null`


<a name="c-sharp-functional-extensions"/>

#### 2.3.2 C# Functional Extensions

2.3.2.1 Return a result instead of `Result.Success(result)` where possible
```csharp
// Bad
Result<MoneyAmount> GetServicePrice(string referenceCode)
{
    var booking = GetBookings());
    if (booking is default)
        return Result.Failure<MoneyAmount>("Could not find booking");

    return Result.Success(new MoneyAmount(booking.TotalPrice, booking.Currency));
}

// Good
Result<MoneyAmount> GetServicePrice(string referenceCode)
{
    var booking = GetBookings());
    if (booking is default)
        return Result.Failure<MoneyAmount>("Could not find booking");

    return new MoneyAmount(booking.TotalPrice, booking.Currency);
}
```


<a name="statements"/>

### 2.4 Statements

2.4.1 Use `is` and `is not` in conditional statements

2.4.2 Do not use braces over one line statements if code block contains one short line
```csharp
// Bad
if (condition is true)
{
    DoAction();
}

// Good
if (condition is true)
    DoAction();
```

2.4.3 Use braces for all, either for zero branches of a statement
```csharp
// Bad
if (condition is true)
    DoAction();
else
{
    DoAnother();
}

// Good
if (condition is true)
    DoAction();
else
    DoAnother();
```

2.4.4 Always use braces if a branch contains more than one line

2.4.5 Split conditions by _three_ lines when use ternary operator
```csharp
// Bad
return x != y ? Result.Failure("Variable missmatch") : Result.Success();

// Good
return x != y
    ? Result.Failure("Variable missmatch")
    : Result.Success();
```

2.4.6 DO NOT inline ternary operators when combine with other expressions
```csharp
❌ $"{(resortFeeTax.included ? "included" : "not included")}. {resortFeeTax.comment}"
```

2.4.7 DO NOT chain ternary operators one after another


<a name="enums"/>

### 2.5 Enums

2.5.1 Keep in mind what Enums may deserialize to default values, and assign `0` to a neutral member:\
```csharp
public enum Ratings
{
    NotRated = 0,
    OneStar = 1,
    TwoStars= 2,
    ...
}
```

2.5.2 Pluralize Enum names:\
❌ `public enum Rating { ... }`\
✔️ `public enum Ratings { ... }`