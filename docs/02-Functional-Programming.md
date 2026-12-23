[← OOP and FP Guide](../README.md) | [← Object-Oriented Programming](01-Object-Oriented-Programming.md) | [Next: Comparing the Two →](03-Comparing-OOP-and-FP.md)

# Functional Programming

A functional program is built by combining functions that turn input values into output values. Data stays as plain, unchanging values, and behavior lives in the functions.

The word "function" is meant in the mathematical sense. In math, $f(x) = x^2$ always gives 9 for 3. It doesn't depend on the time of day, and computing it doesn't change anything else.

## Pure functions

A **pure function** meets two conditions:

1. **Same input, same output.** The result depends only on the arguments.
2. **No side effects.** A **side effect** is anything a function does besides returning a value: changing a variable outside itself, writing a file, printing, or sending a request.

```csharp
decimal taxRate = 0.10m;

Console.WriteLine(ImpureTotal(100m)); // 110.00
taxRate = 0.20m;
Console.WriteLine(ImpureTotal(100m)); // 120.00

Console.WriteLine(PureTotal(100m, 0.10m)); // 110.00
Console.WriteLine(PureTotal(100m, 0.10m)); // 110.00

decimal ImpureTotal(decimal price) => price * (1 + taxRate);

static decimal PureTotal(decimal price, decimal rate) => price * (1 + rate);
```

`ImpureTotal(100m)` gave two answers for the same argument, because it reads a variable that can change. To understand it, you must know the program's history. To understand `PureTotal`, you need only its arguments.

A call to a pure function can always be replaced by its result. `PureTotal(100m, 0.10m)` and `110.00m` are interchangeable everywhere. This property is **referential transparency**, and several practical benefits follow from it:

- **Testing** needs no setup. Pass arguments and check the result.
- **Caching** is safe, because the answer can't go out of date.
- **Running in parallel** is safe, because calls can't interfere with each other.

A program with no side effects at all would be useless, since it could never show a result. The goal is to **keep side effects at the edges**, with as much of the logic as possible in pure functions.

## Immutability

**Immutable** data can't be changed after it is created. To "change" it, you make a new value.

```csharp
var original = new Order("Ada", 3);
var updated = original with { Quantity = 5 };

Console.WriteLine(original); // Order { Customer = Ada, Quantity = 3 }
Console.WriteLine(updated);  // Order { Customer = Ada, Quantity = 5 }

record Order(string Customer, int Quantity);
```

Any code that holds `original` can rely on it. Nobody can change it behind that code's back.

**Isn't all that copying slow?** Less than you might expect, because functional collections share their unchanged parts. Take a **linked list**, where each item points to the next. Adding a new item to the front needs one new node, and the rest is reused:

```mermaid
flowchart LR
    B["list B starts here: 0"] --> A["list A starts here: 1"]
    A --> N2["2"] --> N3["3"]
```

List A is still `1, 2, 3`, and list B is `0, 1, 2, 3`. Sharing is safe *because* nothing can change. This is **structural sharing**, and a collection that keeps its old versions available in this way is a **persistent data structure**. Trees use the same trick: changing one item copies only the path from the root to that item.

There is still a cost. These structures create more objects, and they are usually slower than changing an array in place. That matters in tight loops over large data.

## Functions as values

In a functional style, functions are **first-class**: you can store them in variables, pass them as arguments, and return them, just like numbers. A function that takes or returns another function is a **higher-order function**.

Three of them replace most loops. In C#, they are part of **LINQ** (Language Integrated Query), its built-in set of operations for working with sequences:

| Name | C# name | What it does |
| --- | --- | --- |
| **Map** | `Select` | Transforms every item |
| **Filter** | `Where` | Keeps the items that pass a test |
| **Fold** (or reduce) | `Aggregate`, `Sum` | Combines all items into one result |

```csharp
Order[] orders = [new("Ada", 50m), new("Bob", 20m), new("Ada", 75m)];

// Imperative: describe each step
decimal total = 0m;
foreach (var order in orders)
{
    if (order.Customer == "Ada")
        total += order.Amount;
}
Console.WriteLine(total); // 125

// Functional: describe the result
var functionalTotal = orders
    .Where(order => order.Customer == "Ada")
    .Select(order => order.Amount)
    .Sum();
Console.WriteLine(functionalTotal); // 125

record Order(string Customer, decimal Amount);
```

The first version is **imperative**: it says *how*, step by step, and updates `total` along the way. The second is **declarative**: it says *what* you want. The `order => ...` parts are **lambdas**, small functions without a name.

### Closures

A function can also use variables from the place where it was created. A function together with the variables it captured is a **closure**.

In C#, the type of a function value is written `Func<...>`, with the return type last. `Func<decimal, decimal>` takes a decimal and returns a decimal, and `Func<A, B>` takes an `A` and returns a `B`.

```csharp
var addTax = MakeTaxCalculator(0.10m);
var addHigherTax = MakeTaxCalculator(0.20m);

Console.WriteLine(addTax(100m));       // 110.00
Console.WriteLine(addHigherTax(100m)); // 120.00

static Func<decimal, decimal> MakeTaxCalculator(decimal rate) =>
    price => price * (1 + rate);
```

`MakeTaxCalculator` has already returned, but each lambda still remembers its own `rate`. Creating a specialized function by supplying some of the information early is called **partial application**. Many functional languages do it automatically through **currying**, where a function of two arguments is treated as a function that takes one argument and returns a function waiting for the second.

### Function composition

**Composition** joins functions so that the output of one becomes the input of the next:

```csharp
Func<string, string> trim = text => text.Trim();
Func<string, string> lower = text => text.ToLowerInvariant();
Func<string, string> hyphenate = text => text.Replace(' ', '-');

var toSlug = Compose(Compose(trim, lower), hyphenate);
Console.WriteLine(toSlug("  Hello Functional World ")); // hello-functional-world

// Builds a new function: run first, then pass its result to second.
// The output type of first (B) must match the input type of second.
static Func<A, C> Compose<A, B, C>(Func<A, B> first, Func<B, C> second) =>
    input => second(first(input));
```

It is like snapping pipes together. Each piece is small, tested separately, and reusable, and a pipeline built from pure functions is pure as well.

Note that "composition" has two meanings in this guide. In OOP it is objects containing objects, and in FP it is functions feeding functions. Both build large things from small, independent parts.

## Recursion instead of loops

A traditional loop needs a variable that changes, such as `i++`. Languages without mutable variables use **recursion**, where a function calls itself with new arguments:

```csharp
Console.WriteLine(Sum([1, 2, 3])); // 6

static int Sum(int[] numbers) => numbers switch
{
    [] => 0,                                       // empty: nothing to add
    [var first, .. var rest] => first + Sum(rest)  // first item, then everything after it
};
```

The brackets are **list patterns**, which match a sequence by its shape. `[]` matches an empty one. `[var first, .. var rest]` matches one with at least one item, naming the first item `first` and all the others `rest`.

It runs as `1 + Sum([2, 3])`, then `1 + (2 + Sum([3]))`, then `1 + (2 + (3 + 0))`, which is 6.

Each waiting call uses space on the **call stack**, so a very long list can crash the program with a stack overflow. Functional languages address this with **tail call optimization**. When the recursive call is the very last thing a function does, the current stack frame is no longer needed and can be reused, so the recursion runs as efficiently as a loop. The `Sum` above would not qualify, because it still has to add `first` afterward.

C# doesn't promise this optimization. This `Sum` also has a second cost: `.. var rest` copies the remaining items into a new array on every call, so doubling the length makes about four times as much copying. In C#, prefer loops or LINQ for long sequences, and treat this example as an illustration of the idea. Functional languages usually recurse over linked lists, where "the rest" is already there and needs no copying. Even in functional languages, map, filter, and fold are more common than hand-written recursion.

## Sum types and pattern matching

A **sum type** (also *discriminated union* or *tagged union*) describes a value that is exactly one of a fixed set of cases. Its counterpart is the **product type**, such as a record, which holds all of its fields at once. Together they are called **algebraic data types**. **Pattern matching** checks which case it is and pulls out its data in one step.

```csharp
Console.WriteLine(Describe(new Card("4242"))); // Card ending in 4242
Console.WriteLine(Describe(new Cash()));       // Cash

static string Describe(Payment payment) => payment switch
{
    Cash => "Cash",
    Card(var lastFour) => $"Card ending in {lastFour}",
    BankTransfer(var accountNumber) => $"Transfer from {accountNumber}"
};

closed record Payment;
sealed record Cash : Payment;
sealed record Card(string LastFour) : Payment;
sealed record BankTransfer(string AccountNumber) : Payment;
```

`closed` tells the compiler that these three are the *only* direct kinds of `Payment`. If you add a fourth and forget to update `Describe`, the compiler warns you. This is **exhaustiveness checking**, and it turns a missed case from a run-time surprise into something you see while building. It only helps if you leave out a catch-all `_ => ...` case, which would silently accept the new kind.

Sum types also let you **make illegal states unrepresentable**. A single class with nullable `LastFour` and `AccountNumber` fields could hold both or neither. Here, a card has a `LastFour`, a transfer has an `AccountNumber`, and no other combination can exist.

## Errors as values

Throwing an exception is a side effect: it jumps out of the function, and the return type doesn't mention it. In a functional style, failure is part of the return value.

```csharp
Console.WriteLine(Checkout("3"));    // Ok { Value = 30 }
Console.WriteLine(Checkout("many")); // Error { Message = 'many' is not a number }
Console.WriteLine(Checkout("-1"));   // Error { Message = Quantity must be positive }

static Result<int> Checkout(string input) =>
    ParseNumber(input)
        .Then(RequirePositive)
        .Then(quantity => new Ok<int>(quantity * 10));

static Result<int> ParseNumber(string input) =>
    int.TryParse(input, out var number)
        ? new Ok<int>(number)
        : new Error<int>($"'{input}' is not a number");

static Result<int> RequirePositive(int number) =>
    number > 0
        ? new Ok<int>(number)
        : new Error<int>("Quantity must be positive");

closed record Result<T>
{
    // Runs the next step only if this one succeeded; otherwise passes the error along
    public Result<TNext> Then<TNext>(Func<T, Result<TNext>> next) => this switch
    {
        Ok<T>(var value) => next(value),
        Error<T>(var message) => new Error<TNext>(message)
    };
}
sealed record Ok<T>(T Value) : Result<T>;
sealed record Error<T>(string Message) : Result<T>;
```

`Then` works like a railway switch. While things succeed, each step receives the previous value. At the first error, the remaining steps are skipped and the error travels to the end. For `"many"`, parsing fails, so `RequirePositive` never runs.

This pattern has a famous name. A type that wraps a value, together with a `Then`-like operation that chains steps returning the same kind of wrapper, is a **monad**, provided it follows a few consistency laws. The operation is usually called **bind** or **flatMap**. `Result` handles possible failure, C#'s `IEnumerable` with `SelectMany` handles many values, and `Task` with `await` is a close relative that handles values that arrive later. The formal definition comes from mathematics, but the everyday use is "chain these steps, and let the wrapper deal with the complication in between".

## Pros and cons

| Pros | Why |
| --- | --- |
| **Easy to reason about** | A pure function can be understood from its inputs alone |
| **Easy to test** | No setup, no fakes, and no order-dependent tests |
| **Safer concurrency** | Data that never changes can be shared between threads without locks |
| **Composable** | Small functions combine into larger ones without hidden interactions |
| **Easy to add operations** | A new function doesn't touch existing types |
| **The compiler can help more** | Sum types and exhaustiveness checking catch forgotten cases |

| Cons | Why |
| --- | --- |
| **Extra memory and copying** | Creating new values costs more than changing data in place |
| **Input and output need extra thought** | The real world is stateful, so effects must be separated and managed |
| **Steeper vocabulary** | Terms such as *monad* and *currying* are a barrier for newcomers |
| **Some algorithms are awkward** | Those designed around in-place updates, such as quicksort or many graph algorithms, lose clarity or speed |
| **Can become too terse** | Long chains of functions and lambdas can be harder to read and step through than a plain loop |
| **New cases are spread out** | Adding a case to a sum type means editing every function that matches on it ([page 3](03-Comparing-OOP-and-FP.md#the-expression-problem)) |

---

[← OOP and FP Guide](../README.md) | [← Object-Oriented Programming](01-Object-Oriented-Programming.md) | [Next: Comparing the Two →](03-Comparing-OOP-and-FP.md)
