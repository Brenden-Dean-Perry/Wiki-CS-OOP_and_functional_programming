[← OOP and FP Guide](../README.md) | [Next: Functional Programming →](02-Functional-Programming.md)

# Object-Oriented Programming

An **object** bundles data with the operations that work on that data. An object-oriented program is a set of objects that ask each other to do things by calling methods.

An object has three aspects:

- **State:** the data it holds now, such as a balance of 70.
- **Behavior:** the methods it offers, such as `Withdraw`.
- **Identity:** which object it is. Two accounts that both hold 70 are still two different accounts.

Most object-oriented languages create objects from **classes**. A class is the definition, and each object is an **instance** of it.

Four ideas are usually taught as the pillars of OOP: encapsulation, abstraction, polymorphism, and inheritance. The first three are widely valued. The fourth is the one languages disagree about, so it gets the most space here.

## Encapsulation

**Encapsulation** means an object controls access to its own state. Outside code uses the public methods and can't reach the private data behind them.

The purpose is to protect an **invariant**, a rule that must always be true. In the README's `Account`, the invariant is "the balance is never negative". The constructor and `Withdraw` both enforce it. Because only `Account` can change the balance, you can check the rule by reading one class instead of the whole program.

Encapsulation is more than making fields private and adding a getter and setter for each. If any caller can set any value, nothing is protected:

| Not encapsulated | Encapsulated |
| --- | --- |
| `account.SetBalance(account.GetBalance() - 500m)` | `account.Withdraw(500m)` |
| The caller does the math and must remember the rule | The object does the math and enforces the rule |

The second style is sometimes summarized as **"tell, don't ask"**: tell the object what you want instead of asking for its data and deciding for it.

## Abstraction and polymorphism

**Abstraction** means depending on *what* something does and not on *how* it does it. In C#, an **interface** expresses this. It lists methods without implementing them.

**Polymorphism** ("many forms") means the same call can run different code depending on the object that receives it.

```csharp
INotifier[] notifiers = [new EmailNotifier(), new SmsNotifier()];

foreach (var notifier in notifiers)
    Console.WriteLine(notifier.Send("Your order shipped"));

// Output:
// Email: Your order shipped
// SMS: Your order shipped

interface INotifier
{
    string Send(string message);
}

class EmailNotifier : INotifier
{
    public string Send(string message) => $"Email: {message}";
}

class SmsNotifier : INotifier
{
    public string Send(string message) => $"SMS: {message}";
}
```

The loop contains no `if (type == "email")`. At run time, the program looks at the actual object and picks the matching `Send`. This is **dynamic dispatch**. You can add a `PushNotifier` later without editing the loop.

This particular form is **subtype polymorphism**: an `EmailNotifier` can be used wherever an `INotifier` is expected. Note that it needed only an interface. No class inherited code from another.

## Inheritance

**Inheritance** lets a class (the *derived* class or *subclass*) build on another (the *base* class or *superclass*). It does two separate jobs at once:

1. **Subtyping:** a `SavingsAccount` can be used wherever an `Account` is expected.
2. **Code reuse:** `SavingsAccount` automatically gets the fields and methods of `Account`.

```csharp
Animal pet = new Dog("Rex");
Console.WriteLine(pet.Introduce()); // I'm Rex and I say Woof

abstract class Animal(string name)
{
    protected abstract string Sound { get; }
    public string Introduce() => $"I'm {name} and I say {Sound}";
}

class Dog(string name) : Animal(name)
{
    protected override string Sound => "Woof";
}
```

`class Animal(string name)` is a **primary constructor**, a short way to declare the values needed to create an object. They can be used anywhere inside the class. `: Animal(name)` means that `Dog` inherits from `Animal` and passes the name along. `abstract` marks a member that subclasses must supply, `virtual` (used below) marks one they may replace, and `override` supplies or replaces it.

`Dog` reuses `Introduce` and fills in only the part that differs. For a small, stable family of types, this works very well.

### Where inheritance goes wrong

Interfaces provide subtyping without sharing code, and composition (below) shares code without subtyping. Inheritance ties the two together, and that causes three well-known problems.

**1. The fragile base class problem.** A subclass can depend on *how* the base class works inside, not only on what it promises. Here a subclass tries to count the items added to a bag:

```csharp
var bag = new CountingBag();
bag.AddRange(["a", "b", "c"]);
Console.WriteLine(bag.AddCount); // 6

class Bag
{
    private readonly List<string> _items = [];

    public virtual void Add(string item) => _items.Add(item);

    public virtual void AddRange(string[] items)
    {
        // Add is virtual, so this runs the subclass's version if there is one
        foreach (var item in items) Add(item);
    }
}

class CountingBag : Bag
{
    public int AddCount { get; private set; }

    public override void Add(string item)
    {
        AddCount++;
        base.Add(item);
    }

    public override void AddRange(string[] items)
    {
        AddCount += items.Length;
        base.AddRange(items); // calls the overridden Add above, so each item counts twice
    }
}
```

Three items were added, but the count is 6. Step by step:

| Step | What runs | `AddCount` |
| --- | --- | --- |
| 1 | `CountingBag.AddRange` adds 3 to the count | 3 |
| 2 | It calls `Bag.AddRange`, which loops and calls `Add` | 3 |
| 3 | `Add` is overridden, so each call runs `CountingBag.Add` | 4, 5, 6 |

You could "fix" this by not counting in `AddRange`. But then the subclass is correct only while `Bag.AddRange` happens to call `Add`. If the author of `Bag` later makes `AddRange` faster by skipping `Add`, the count silently becomes 0. The base class can't be changed safely, because it doesn't know what its subclasses rely on. So inheritance weakens encapsulation: the internals of the base class leak into the subclass.

**2. The diamond problem.** If a class could inherit from two classes that share a base, which version of the shared parts would it get?

```mermaid
classDiagram
    Device <|-- Scanner
    Device <|-- Printer
    Scanner <|-- Copier
    Printer <|-- Copier
```

If `Scanner` and `Printer` both override `Device.Start()`, it is unclear which one `Copier` should run. If `Device` has a `powerOn` field, it is also unclear whether `Copier` holds one copy or two. Every language that allows this must define rules for it, and many languages avoid the question by allowing only one base class. [Page 4](04-How-Languages-Use-These-Ideas.md#inheritance) shows who chose what.

**3. The hierarchy is hard to get right.** A subclass inherits everything, including things that make no sense for it. If `Bird` has a `Fly` method, then `Penguin` inherits a method it can't honor. This breaks the **Liskov substitution principle**: code that works with the base type must keep working when given any subtype. "Is a penguin a bird?" is true in biology, but the question that matters is "can it do everything this class promises?"

### Composition as the alternative

**Composition** means an object *has* another object and uses it, where inheritance says it *is* one. Here is the counter again:

```csharp
var bag = new CountingBag(new Bag());
bag.AddRange(["a", "b", "c"]);
Console.WriteLine(bag.AddCount); // 3

interface IBag
{
    void Add(string item);
    void AddRange(string[] items);
}

class Bag : IBag
{
    private readonly List<string> _items = [];

    public void Add(string item) => _items.Add(item);

    public void AddRange(string[] items)
    {
        foreach (var item in items) Add(item);
    }
}

class CountingBag(IBag inner) : IBag
{
    public int AddCount { get; private set; }

    public void Add(string item)
    {
        AddCount++;
        inner.Add(item);
    }

    public void AddRange(string[] items)
    {
        AddCount += items.Length;
        inner.AddRange(items); // inner uses its own Add, so nothing is counted twice
    }
}
```

Now `Bag.AddRange` calls `Bag`'s own `Add`. It has no idea that `CountingBag` exists, so the count is right however `Bag` works inside. The cost is that `CountingBag` must forward every method by hand.

This is why experienced object-oriented programmers say **"favor composition over inheritance"**. It doesn't mean "never inherit". Inheritance fits when the subtype truly satisfies the base class's whole contract and the base class was designed to be extended.

## Pros and cons

| Pros | Why |
| --- | --- |
| **Rules live with the data** | Encapsulation gives each invariant a single place to be enforced |
| **Easy to add new types** | A new class that implements an existing interface works with existing code |
| **Good fit for things with identity** | Windows, connections, and game characters persist and change over time |
| **Replaceable parts** | Code that depends on an interface can be given a different implementation, such as a fake one for tests |
| **Familiar and well supported** | Most mainstream languages, frameworks, and tools support it |

| Cons | Why |
| --- | --- |
| **Mutable state is hard to follow** | The result of a method can depend on every call made before it |
| **Sharing causes surprises** | When two parts of a program hold the same object, a change made by one affects the other |
| **Concurrency needs care** | Threads that change the same object need locks or similar protection |
| **Deep hierarchies are rigid** | A change to a base class affects every subclass |
| **Can add ceremony** | A simple calculation may end up spread over several classes and interfaces |
| **New operations are spread out** | Adding a method to an interface means editing every class that implements it ([page 3](03-Comparing-OOP-and-FP.md#the-expression-problem)) |

---

[← OOP and FP Guide](../README.md) | [Next: Functional Programming →](02-Functional-Programming.md)
