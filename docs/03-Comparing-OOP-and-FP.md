[← OOP and FP Guide](../README.md) | [← Functional Programming](02-Functional-Programming.md) | [Next: How Languages Use These Ideas →](04-How-Languages-Use-These-Ideas.md)

# Comparing OOP and FP

Both paradigms aim for programs that can be understood and changed one piece at a time. They differ in what they consider a piece. Michael Feathers [put the contrast this way](https://functional.computer/blog/moving-parts): OO makes code understandable by *encapsulating* moving parts, and FP does it by *minimizing* moving parts.

## Side by side

| Question | OOP | FP |
| --- | --- | --- |
| How are data and behavior arranged? | Together, in objects | Separately, as data types and functions |
| How does something change over time? | The object's state is updated | A new value is computed from the old one |
| What makes two things equal? | Usually identity: is it the same object? | Usually value: is the content the same? |
| How is behavior swapped? | Pass an object that implements an interface | Pass a function |
| How is a choice between cases made? | Dynamic dispatch: each class has its own method | Pattern matching: one function lists all cases |
| How are details hidden? | Private members | Closures, and modules that hide constructors |
| How is repetition expressed? | Usually loops | Map, filter, fold, and recursion |
| How is failure reported? | Usually exceptions | Usually return values |

These are tendencies, not laws. Immutable objects are good OOP, and functional languages have ways to manage state.

## Many patterns are the same idea

An interface with one method and a function parameter do the same job. The object-oriented **Strategy pattern** makes behavior swappable by wrapping it in an object. In a functional style, you pass the function itself:

```csharp
// OOP: behavior wrapped in an object
var shop = new Checkout(new HolidayDiscount());
Console.WriteLine(shop.Total(100m)); // 80.0

// FP: behavior passed as a function
Console.WriteLine(Total(100m, price => price * 0.8m)); // 80.0

static decimal Total(decimal price, Func<decimal, decimal> discount) => discount(price);

interface IDiscount { decimal Apply(decimal price); }

class HolidayDiscount : IDiscount
{
    public decimal Apply(decimal price) => price * 0.8m;
}

class Checkout(IDiscount discount)
{
    public decimal Total(decimal price) => discount.Apply(price);
}
```

The functional version is shorter. The object version gives the behavior a name and leaves room to grow, for example if a discount later needs a description and an expiry date too.

The link goes deeper. A closure is a function carrying data, and an object is data carrying functions. An object with one method and a closure can each be written as the other. C# relies on this: it compiles a capturing lambda into a method on a small hidden class whose fields hold the captured variables.

## The expression problem

This is the most useful difference to understand, because it is about what each style makes easy to change.

Suppose a program has shapes (circle, square) and operations on them (area). Think of a grid, where every cell needs some code:

| | Area | *Perimeter (new operation)* |
| --- | --- | --- |
| **Circle** | ✔ | ? |
| **Square** | ✔ | ? |
| ***Triangle (new type)*** | ? | ? |

**OOP groups the code by row.** Each type is a class holding all its operations:

```csharp
Shape[] shapes = [new Circle(1), new Square(2)];
foreach (var shape in shapes)
    Console.WriteLine($"{shape.Area():0.00}");

// Output:
// 3.14
// 4.00

abstract class Shape
{
    public abstract double Area();
}

class Circle(double radius) : Shape
{
    public override double Area() => Math.PI * radius * radius;
}

class Square(double side) : Shape
{
    public override double Area() => side * side;
}
```

**FP groups the code by column.** Each operation is a function covering all the types:

```csharp
Shape[] shapes = [new Circle(1), new Square(2)];
foreach (var shape in shapes)
    Console.WriteLine($"{Area(shape):0.00}");

// Output:
// 3.14
// 4.00

static double Area(Shape shape) => shape switch
{
    Circle(var radius) => Math.PI * radius * radius,
    Square(var side) => side * side
};

closed record Shape;
sealed record Circle(double Radius) : Shape;
sealed record Square(double Side) : Shape;
```

Now try to extend each one:

| Change | OOP | FP |
| --- | --- | --- |
| Add **Triangle** (a new row) | **Easy:** write one new class. Nothing else changes | **Spread out:** edit every function that matches on `Shape` |
| Add **Perimeter** (a new column) | **Spread out:** edit every class | **Easy:** write one new function. Nothing else changes |

Each style makes one direction easy at the expense of the other. The challenge of making *both* easy, without editing existing code and without losing type safety, is known as the **expression problem**. The name comes from [Philip Wadler in 1998](https://homepages.inf.ed.ac.uk/wadler/papers/expression/expression.txt). Some language features address it, such as type classes in Haskell and traits in Rust.

It gives you a practical question for any design: **which will grow, the types or the operations?**

- A drawing tool where plugins add new shapes grows in **types**, so OOP fits.
- A compiler has a fixed set of syntax nodes but keeps gaining analyses and optimizations. It grows in **operations**, so FP fits.

"Spread out" isn't always bad. When you add a case to a `closed` type, the compiler warns at each `switch` expression that doesn't handle it, which gives you a list of places to visit. There are two limits: this is a warning unless your project treats warnings as errors, and a `switch` with a catch-all `_` case gets no warning at all. OOP has a similar safety net in the other direction. When you add an abstract method, every class that lacks it stops compiling.

## Concurrency

Suppose two threads each deposit 10 into a shared, mutable account holding 100. `balance += 10` looks like one step but is really three: read, add, write.

| Time | Thread A | Thread B | Stored balance |
| --- | --- | --- | --- |
| 1 | reads 100 | | 100 |
| 2 | | reads 100 | 100 |
| 3 | writes 110 | | 110 |
| 4 | | writes 110 | **110** (should be 120) |

One deposit is lost. This is a **race condition**. It needs two ingredients: data that is *shared* and data that *changes*. Each approach removes a different one:

- **OOP** keeps both and controls the timing, typically with a **lock** that lets one thread in at a time. Forgetting a lock brings the bug back, and taking locks in the wrong order can freeze the program (a **deadlock**).
- **FP** removes the change. Immutable values can be read by any number of threads.

FP doesn't make the problem vanish. If the program needs one current balance, *something* must still be updated. Functional languages shrink that to a few controlled places, such as an **atomic reference**: a variable that switches from one immutable value to the next in a single step, so no thread can see or cause a half-finished update.

## Performance

Neither paradigm is always faster, but their typical costs differ:

- **FP** creates more short-lived values. Garbage collectors handle these well, but updating a large array in place is still cheaper than building new versions.
- **OOP** designs with many small objects scatter data across memory. Following references from object to object is slower than reading through a compact array.
- **FP** gives a compiler more freedom to reorder, cache, or run work in parallel, because pure calls can't affect each other.

For most business software, databases and networks dominate the running time, so clarity matters more. Measure before changing style for speed.

## Choosing

| Situation | Leans toward | Reason |
| --- | --- | --- |
| Data pipelines, reports, calculations | FP | Input becomes output, with no lasting state |
| Business rules that need thorough testing | FP | Pure functions test easily |
| Heavy parallel processing | FP | Immutable data is safe to share |
| Fixed set of cases, growing set of operations | FP | New functions don't touch old code |
| User interface widgets, connections, devices | OOP | Long-lived things with identity and state |
| Plugins and swappable services | OOP | Interfaces define a clear contract, and new types slot in |
| Code built on an object-oriented framework | OOP | Working against the framework costs more than it gains |

The habits of your team and the conventions of your language count too. Idiomatic code in either style beats clever code that fights its surroundings.

## Combining them

Many well-designed programs use FP for decisions and OOP for structure. A popular arrangement is the **functional core, imperative shell**, a name from [Gary Bernhardt](https://www.destroyallsoftware.com/screencasts/catalog/functional-core-imperative-shell):

```mermaid
flowchart LR
    I["Shell: read input and load data"] --> C["Core: pure functions decide what should happen"]
    C --> O["Shell: save, print, send"]
```

```csharp
// Shell: an object that owns state and side effects
var service = new AccountService();
service.Withdraw(30m);
service.Withdraw(500m);

// Output:
// Approved, balance is 70
// Declined, balance is 70

class AccountService
{
    private Account _account = new(100m);

    public void Withdraw(decimal amount)
    {
        var (account, approved) = AccountRules.Withdraw(_account, amount);
        _account = account;
        Console.WriteLine($"{(approved ? "Approved" : "Declined")}, balance is {account.Balance}");
    }
}

// Core: immutable data and a pure function
record Account(decimal Balance);

static class AccountRules
{
    public static (Account Account, bool Approved) Withdraw(Account account, decimal amount) =>
        amount > 0 && amount <= account.Balance
            ? (account with { Balance = account.Balance - amount }, true)
            : (account, false);
}
```

- `AccountRules` contains every decision and no side effects. You can test it without a database, a console, or any fakes.
- `AccountService` holds the state and does the printing. It contains almost no logic, so there is little in it to get wrong.

You can apply the same thinking without restructuring anything:

- Make data immutable by default, and allow mutation where it has a clear benefit.
- Use classes to guard real invariants, not to group unrelated functions.
- Prefer composition and interfaces to deep inheritance.
- Keep calculations separate from input and output.
- Mutation *inside* a function is fine if nobody outside can see it. A function that fills a local list and returns it is still pure from the caller's point of view.

---

[← OOP and FP Guide](../README.md) | [← Functional Programming](02-Functional-Programming.md) | [Next: How Languages Use These Ideas →](04-How-Languages-Use-These-Ideas.md)
