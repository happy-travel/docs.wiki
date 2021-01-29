# Unit Test Guidelines


## 1. Workflow Summary

1.1 As much code as possible should be covered by unit tests.

1.2 Unit tests are written as a part of the task, by a developer who does the task. Some unit tests may be written to identify a bug and to fix it.

1.3 Build and deploy with failing unit tests _must_ be prohibited.


## 2. Main Concepts
> The most important unit tests purpose is to make code stable, predictable and modular. 

2.1 Tests should execute quickly (in milliseconds).

2.2 Tests should not use any external resources (database, caches, file system etc.).

2.3 Test should be free of side effects and should execute in same way every time they executed. There should not be any random numbers, GUID generation, or system time usage.

2.4 Every test should test one isolated functional item and one logical case. In most cases test should check only one aspect (one assertion).

2.5 Tests should not rely on internal functionality and should use only output parameters (external interface) or dependency mocks checks ([Black box testing](https://en.wikipedia.org/wiki/Black-box_testing)).

2.6 Tests _must not_ depend on running order.

2.7 Each test _must_ be isolated from other tests by their logic and _must not_ share resources.

2.8 Tests should be readable and have clear meaning from the first or second glance.

2.9 Tests should contain as little logic as possible.


## 3. Formatting and Code Organization

### 3.1 Namespaces, folders, class names

#### 3.1.1 Test classes

3.1.1.1 Unit tests should be placed in the separate project with a namespace: `HappyTravel.{ProjectName}.UnitTests`, in `Tests` subfolder.

3.1.1.2 Test path to test folder (and namespace) should match the following rule: `/{ProjectNamespace}/Tests/{ClassUnderTestNamespace}/{ClassUnderTestName}Tests/{LogicalFunctionName}`.

_Example:_ for the following class
```csharp
namespace HappyTravel.Edo.Api.Services.Markups
{
    public class MarkupService : IMarkupService
    {
    }
    ...
}
```

The path should be `HappyTravel.Edo.UnitTests/Tests/Services/Markups/MarkupServiceTests`, and the namespace should correspond folder: `HappyTravel.Edo.UnitTests.Tests.Services.Markups.MarkupServiceTests`.

3.1.1.3 A test class name depends on the testing functionality. 

_Example:_  if we want to test markup disabling, the class name should be something like `MarkupDisable`.


#### 3.1.2 Mocks

3.1.2.1 Common mocks (used by many tests) should be places in `/{PorjectNamespace}/Mocks`. Special mocks that are used only for a single test can be placed inside test or in the same folder.


### 3.2 Methods

#### 3.2.1 Naming 

3.2.1.1 Every test method should be named as an easy to read and descriptive sentence in English.

_Example:_ `Markups_should_be_applied_if_enabled`


#### 3.2.2 Organizing

3.2.2.1 Every method should contain AA or AAA blocks (AAA is better). Arrange, Act, Assert blocks should be separated from each other with a blank line and should be formatted like:

|Block|Description
|-------|-|
|Arrange|preparing test data, mocks and a class under test
|Act    |executing a function under a test
|Assert |check results

_Example:_
```csharp
var searchId = new Guid("45a364fb-33be-4115-97fe-c94090d86452");
var supplierSearchState = CreateSupplierAvailabilitySearchState(searchId, supplierTaskState);

var wideSearchState = WideAvailabilitySearchState.FromSupplierStates(searchId, new[] {(supplier, supplierSearchState: supplierSearchState)});
            
Assert.Equal(supplierTaskState, wideSearchState.TaskState);
```


### 3.3 Class structure

3.3.1 Every test method should use its own test data (or own copy of test data). Getting or creating test data should be done inside a tests method where possible.

3.3.2 In some cases complex test data initialization can be moved to constructor, in such cases the whole test class should implement _IDisposable_ interface (by XUnit convention: [https://xunit.net/docs/shared-context](https://xunit.net/docs/shared-context)).


#### 3.3.3 Class size 

3.3.3.1 Test class size should be less that 200 lines if possible. Some tests can be larger, depending on the test data. Every test class should contain less than 10 methods. If there are more methods, need to consider splitting to separate classes by the logic.