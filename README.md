# Object-Oriented and Functional Programming

Imagine two ways to run a coffee shop.

In the first, you hire a barista. You say "one latte, please". The barista knows the recipes, keeps track of the milk, and updates the stock. You never touch the fridge. You ask, and the barista looks after the details.

In the second, you write a recipe card: *espresso + milk → latte*. The card remembers nothing and changes nothing. The same ingredients always give the same drink, and anyone can follow it at any time. To make a more complex drink, you feed the result of one card into the next.

The barista is an **object**. The recipe card is a **pure function**. Organizing a program around the first is **object-oriented programming (OOP)**. Organizing it around the second is **functional programming (FP)**.

Both are **programming paradigms**: styles of structuring a program, each with its own idea of what the basic building block is. They are not languages, and you don't have to pick just one. Most modern languages support some of each.

## The problem both of them solve

Programs get hard to change when any line of code can modify any piece of data. Here the bank's rule is "no overdrafts", but nothing enforces it:

```csharp
decimal balance = 100m;

// Somewhere else in the program, someone forgets to check the balance
balance -= 500m;

Console.WriteLine(balance); // -400
```

With one variable, the bug is easy to find. With thousands of variables and dozens of developers, you have to read the whole program to learn who might have broken the rule. **State** (data a program remembers and can change over time) is the source of the difficulty, and the two paradigms handle it in opposite ways:

- **OOP controls who can change state.** It hides the data inside an object, and all changes go through that object's methods.
- **FP avoids changing state.** Existing data never changes. Functions compute new values from old ones.

## A first example, both ways

### The object-oriented version

```csharp
var account = new Account(100m);

Console.WriteLine(account.Withdraw(30m));  // True
Console.WriteLine(account.Withdraw(500m)); // False
Console.WriteLine(account.Balance);        // 70

class Account
{
    public decimal Balance { get; private set; }

    public Account(decimal openingBalance)
    {
        // Reject a bad starting value, so no Account ever breaks the rule
        ArgumentOutOfRangeException.ThrowIfNegative(openingBalance);
        Balance = openingBalance;
    }

    public bool Withdraw(decimal amount)
    {
        if (amount <= 0 || amount > Balance) return false;
        Balance -= amount;
        return true;
    }
}
```

- `class Account` is a blueprint. `new Account(100m)` creates an **object** from it, with its own balance.
- The **constructor**, `public Account(...)`, runs once when the object is created. It refuses a negative opening balance.
- `private set` means that only code inside `Account` can change `Balance`. The line `account.Balance = -400m;` would not compile.
- `Withdraw` is a **method**, a function that belongs to the object. It refuses any withdrawal that would break the rule. Between them, the constructor and `Withdraw` are the only ways to set the balance, so it can never be negative.
- After the first call, the *same* account holds 70. The object changed.

### The functional version

```csharp
var opened = new Account(100m);
var (afterRent, rentPaid) = Withdraw(opened, 30m);
var (afterCar, carPaid) = Withdraw(afterRent, 500m);

Console.WriteLine(rentPaid);          // True
Console.WriteLine(carPaid);           // False
Console.WriteLine(afterCar.Balance);  // 70
Console.WriteLine(opened.Balance);    // 100

// Returns two values: the resulting account, and whether it worked
static (Account Account, bool Approved) Withdraw(Account account, decimal amount) =>
    amount <= 0 || amount > account.Balance
        ? (account, false)
        : (account with { Balance = account.Balance - amount }, true);

record Account(decimal Balance);
```

- `record Account` is only data. It has no behavior of its own, and its `Balance` can't be reassigned after creation.
- `Withdraw` is a separate function. It takes an account and returns two values together (a **tuple**): the resulting account, and whether the withdrawal was approved.
- `with` makes a **copy** that has a different balance. The original is untouched, so `opened` still holds 100.
- When the withdrawal is refused, nothing needs undoing. The function returns the account it was given, along with `false`. [Page 2](docs/02-Functional-Programming.md#errors-as-values) shows a richer way to return a failure.

Both versions keep the withdrawal rule in one place. The difference is what happens to the data: the object **changes**, while the function **returns something new**.

> **One caveat.** In this C# version, other code can still write `account with { Balance = -400m }`. Immutability stops values from *changing*, but it doesn't by itself stop someone from *creating* a bad one. For that, functional programs also hide constructors, which is an idea shared with OOP. The paradigms overlap more than their slogans suggest.

## Why they were created

**OOP grew out of modeling the real world.** In the 1960s, Ole-Johan Dahl and Kristen Nygaard at the Norwegian Computing Center were modeling real systems and wanted a language suited to **simulation**. In a traffic simulation, it is natural to give each vehicle its own data and behavior, and to treat a car and a bus as two kinds of the same thing. Their language, [Simula 67](https://www.mn.uio.no/english/services/it/simula/bibliography/history/sk-the-birth-of-simula.pdf), introduced classes and subclasses. In the 1970s, Alan Kay's group at Xerox PARC built [Smalltalk](https://worrydream.com/EarlyHistoryOfSmalltalk/) around the idea of objects sending messages to each other, and Kay coined the term "object-oriented".

**FP grew out of mathematics.** In the 1930s, Alonzo Church created the [**lambda calculus**](https://www.cs.kent.ac.uk/people/staff/dat/tfp12/tfp12.pdf), a system that describes all computation using only functions. In 1958, John McCarthy [began Lisp](https://www-formal.stanford.edu/jmc/history/lisp/node3.html), the first widely used language with roots in that idea. Interest grew again after John Backus, who had led the creation of Fortran, argued in his [1977 Turing Award lecture](https://www.cs.tufts.edu/~nr/backus-lecture.html) that ordinary languages were held back by updating memory one word at a time.

## At a glance

| | Object-oriented | Functional |
| --- | --- | --- |
| Basic building block | Object: data and behavior together | Function: behavior separate from data |
| State | Allowed, but hidden inside objects | Avoided. New values replace old ones |
| Main way to reuse code | Composition, interfaces, inheritance | Combining functions |
| Easy to add later | New *types* | New *operations* |
| Typical strength | Long-lived things with identity | Transforming data |

Each row is explained in the pages below.

## Pages

Read them in order if the topic is new to you. If you already know both styles, start with page 3.

| Page | What it covers |
| --- | --- |
| [1. Object-Oriented Programming](docs/01-Object-Oriented-Programming.md) | Encapsulation, abstraction, polymorphism, and inheritance, why inheritance causes trouble, and the pros and cons |
| [2. Functional Programming](docs/02-Functional-Programming.md) | Pure functions, immutability, higher-order functions, sum types, errors as values, and the pros and cons |
| [3. Comparing the Two](docs/03-Comparing-OOP-and-FP.md) | The same problem solved both ways, what each makes easy, how to choose, and how to combine them |
| [4. How Languages Use These Ideas](docs/04-How-Languages-Use-These-Ideas.md) | Which languages allow, limit, or leave out ideas such as inheritance and mutation, and why |

The examples are in C#, which supports both styles well. Each one is a complete program that you can save as `example.cs` and run with `dotnet run example.cs`. They assume a current SDK (.NET 11, C# 15), because the `closed` keyword on pages 2 and 3 needs it. Page 4 also has short Go and Rust examples, because it is about how those languages differ.
