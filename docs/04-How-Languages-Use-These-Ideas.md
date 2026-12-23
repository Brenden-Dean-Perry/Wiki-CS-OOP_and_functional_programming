[← OOP and FP Guide](../README.md) | [← Comparing the Two](03-Comparing-OOP-and-FP.md)

# How Languages Use These Ideas

Languages are rarely purely one or the other. Designers pick ideas from both paradigms, restrict some of them, and leave others out on purpose. This page looks at those choices and the reasons behind them.

- [Inheritance](#inheritance)
- [Mutation](#mutation)
- [Sum types](#sum-types)
- [Functions as values](#functions-as-values)
- [Tail calls](#tail-calls)
- [Summary table](#summary-table)
- [The overall trend](#the-overall-trend)

## Inheritance

No idea on this page divides language designers more. [Page 1](01-Object-Oriented-Programming.md#where-inheritance-goes-wrong) explained the problems. Languages respond in roughly four ways, from most to least permissive.

### Allow multiple inheritance, and define rules

**C++** and **Python** let a class inherit from several classes, and accept the complexity in exchange for the power. They answer the diamond problem differently:

- **C++** by default gives the `Copier` *two* copies of `Device`, one through each parent. Marking `Scanner`'s and `Printer`'s inheritance as `virtual` [merges them into one](https://isocpp.org/wiki/faq/multiple-inheritance). An ambiguous call is a compile error until the programmer says which one is meant. This fits the C++ approach of giving programmers control and trusting them with it.
- **Python** puts all the classes into a single search order, called the **method resolution order (MRO)**. For the diamond it is `Copier`, `Scanner`, `Printer`, `Device`, and the first match wins. There is never ambiguity, but `super()` may call a sibling class instead of the parent, which surprises people.

### Allow only one base class

**Java** and **C#** allow one base class and any number of interfaces. The Java documentation gives the reason: extending several classes would bring the problems of [multiple inheritance of state](https://dev.java/learn/language/oop/inheritance/what-is-inheritance/), such as constructors from different superclasses setting the same field.

Interfaces avoid this because they hold no instance fields. Both languages now allow **default methods**, which are interface methods with a body. That brings back a mild form of the diamond problem, since two interfaces can supply conflicting bodies. The compiler handles it by requiring you to resolve the conflict.

**Ruby** and **Scala** also have one base class, but add **mixins** (Ruby modules, Scala traits), which are units of reusable code that can be mixed into a class. Like Python, they put everything in one linear order to avoid ambiguity.

**JavaScript** gets a similar result by a different route. It has no classes underneath. Each object links to one other object, its **prototype**, and a property that isn't found on the object is looked up there. The `class` syntax is a layer on top of that mechanism.

### Allow it, but make it opt-in

Some languages have inheritance but don't enable it by default, on the view that a class is safe to extend only if its author planned for it.

- **Kotlin** classes are [final by default](https://kotlinlang.org/docs/inheritance.html), and must be marked `open` to be extended. This follows a rule from Joshua Bloch's *Effective Java*: design and document for inheritance, or else prohibit it.
- **C#** classes can be extended by default, but their *methods* can't be overridden unless marked `virtual`. Its lead designer, Anders Hejlsberg, [gave two reasons](https://www.artima.com/articles/versioning-virtual-and-override): performance and, more importantly, versioning. Java makes the opposite choice, so methods are overridable unless marked `final`.
- **Swift** requires `open` before code in other modules can subclass a class. It also steers people toward structs, which are copied instead of shared and can't inherit at all. Its preferred tool for sharing behavior is the **protocol**, Swift's name for an interface. Apple's [introduction to protocol-oriented programming](https://developer.apple.com/videos/play/wwdc2015/408/) criticizes classes for implicit sharing and for allowing only one superclass.
- **F#** supports inheritance mainly so that it can work with .NET libraries. Its [design guidelines](https://learn.microsoft.com/en-us/dotnet/fsharp/style-guide/component-design-guidelines) advise against using it as a way to extend code.

The versioning reason is the fragile base class problem again. Every overridable method is a promise to unknown subclasses, so a language that makes everything overridable makes promises the author never intended.

### Leave it out

**Go** has no classes and no inheritance. Its designers felt that type hierarchies had been [overused](https://go.dev/talks/2012/splash.article), and that early decisions about a hierarchy are hard to undo later. Go separates the two jobs of inheritance:

- **Subtyping** comes from interfaces. A type satisfies an interface just by having the right methods, with [no declaration needed](https://go.dev/doc/faq#inheritance).
- **Code reuse** comes from **embedding**, which places one struct inside another and makes its methods available on the outer one.

Embedding looks like inheritance but is really composition, and this example shows the difference:

```go
package main

import "fmt"

type Animal struct{}

func (a Animal) Sound() string     { return "..." }
func (a Animal) Introduce() string { return "I say " + a.Sound() }

type Dog struct {
	Animal // embedded: Dog gets Sound and Introduce
}

func (d Dog) Sound() string { return "Woof" }

func main() {
	dog := Dog{}
	fmt.Println(dog.Sound())     // Woof
	fmt.Println(dog.Introduce()) // I say ...
}
```

With inheritance and an overridable `Sound`, `Introduce` would say "Woof". In Go, `Introduce` belongs to `Animal` and knows nothing about `Dog`, so it calls `Animal`'s own `Sound`. That is exactly what prevents the `CountingBag` bug on page 1.

**Rust** has no struct inheritance either. The [Rust book](https://doc.rust-lang.org/book/ch18-01-what-is-oo.html) argues that inheritance tends to share more code than necessary, because a subclass takes all of its parent's characteristics whether they fit or not. Rust uses **traits** instead. A trait is like an interface that can include default methods, and you can implement your own trait for types you didn't write:

```rust
trait Describe {
    fn name(&self) -> String;

    // Default method: shared code without a base class
    fn describe(&self) -> String {
        format!("This is {}", self.name())
    }
}

struct Dog;

impl Describe for Dog {
    fn name(&self) -> String {
        "a dog".to_string()
    }
}

// i32 is a built-in type, and it can still gain the trait
impl Describe for i32 {
    fn name(&self) -> String {
        format!("the number {self}")
    }
}

fn main() {
    println!("{}", Dog.describe()); // This is a dog
    println!("{}", 7.describe());   // This is the number 7
}
```

A trait has no fields, so types share behavior but never state. That removes the hardest part of the diamond problem.

**Haskell**, **Clojure**, **Elixir**, and **Erlang** have no class inheritance because they are not built from objects that carry their own methods. They still have polymorphism. Haskell has **type classes**, which influenced Rust's traits. Clojure and Elixir have **protocols**, which are also similar to interfaces. Clojure's documentation says plainly that [tying polymorphism to inheritance is bad](https://clojure.org/reference/datatypes), and offers the two separately.

### What the pattern shows

Languages that restrict or drop inheritance keep *subtyping* or something close to it, and they keep *code reuse*. What they reject is **getting both through one mechanism that also exposes a parent's internals**. Polymorphism has remained popular everywhere.

## Mutation

Inheritance is OOP's most disputed idea. Unrestricted mutation is the one FP disputes.

**Haskell: tracked by the type system.** An ordinary Haskell function can't print, read a file, or change a variable. Code that does so has a type that says so, such as `IO String`, meaning "an action that produces a string when run". One reason is **lazy evaluation**: Haskell computes a value only when it is needed, so the order of evaluation is hard to predict. Side effects that ran at unpredictable times would be unusable, so the language had to separate them. Its designers [describe purity](https://www.cse.sc.edu/~mgv/csce590f20/haskell/historyOfHaskell2007.pdf) as an unavoidable result of choosing laziness. The benefit is that a function's type tells you whether it is pure. The cost is that adding a side effect deep inside pure code means changing the types of the functions around it.

**Erlang and Elixir: data never changes.** Erlang was built at Ericsson for telephone systems that must keep running when parts of them fail, a goal set out in co-creator [Joe Armstrong's thesis](https://mirror.its.dal.ca/freebsd/distfiles/erlang-doc/r13/armstrong_thesis_2003.pdf). A program consists of many lightweight **processes** that share no memory and communicate only by messages. With nothing shared, a crashing process can't leave half-changed data for the others, and it can be restarted cleanly. State still exists, held by a process that passes the new state to itself on each step. Isolated units that own private state and exchange messages are, interestingly, close to Alan Kay's original idea of objects.

**Clojure: identity kept separate from value.** Data is immutable, but special **reference types** can point to a new value over time. Clojure's [explanation of state](https://clojure.org/about/state) treats an identity as a series of values over time. "Your account" is the identity, and "a balance of 70" is one of its values. Typical OOP merges the two in a single mutable object.

**Rust: mutable or shared, not both.** A race condition needs data that is both shared and changing. OOP hides the change, and FP forbids it. Rust instead forbids the *combination*. At any moment, a value can have either many readers or exactly one writer. The compiler checks this, apart from special types that move the check to run time. The result is in-place speed together with much of the safety of immutability. The cost is that some designs, especially objects that point to each other, are harder to write.

**Java, C#, Python, and JavaScript: mutable, with immutable options.** These languages have huge amounts of existing code that depends on mutation, so immutability is something you choose: records in Java and C#, frozen dataclasses in Python, and `Object.freeze` in JavaScript. Be aware that most of these are **shallow**. A C# record that holds a `List` can't be given a different list, but the list's contents can still change. The same trap applies to JavaScript's `const`, which fixes the variable and not the object it refers to.

## Sum types

Sum types came from functional languages and spread widely, because "exactly one of these cases" is so common in real programs.

- **Rust** and **Swift** have them as enums that carry data, and use them for a basic safety feature. In place of a `null` that any reference might hold, they have an `Option` (or `Optional`) type, and the compiler makes you handle the empty case.
- **Java** and **Kotlin** express them as **sealed** types, and **C#** as **`closed`** types. This is an elegant merger: an object-oriented hierarchy whose list of direct subtypes is fixed, so that functional pattern matching can be checked for completeness. C# also has `union`, for grouping types that aren't related.
- **Go** left them out deliberately. Its designers considered them, but found that they [overlapped with interfaces in confusing ways](https://go.dev/doc/faq#variant_types). Go programs use an interface plus a **type switch**. The cost is that the compiler won't tell you about a missed case.

## Functions as values

This is FP's greatest success. Every language on this page supports passing functions around, though with some interesting limits.

- **Java** lambdas can only capture local variables that never change after they are assigned (**effectively final**). The language specification explains that capturing changing variables would be likely to cause concurrency problems. **C#** made the opposite choice: a lambda captures the variable itself and sees later changes. That is more flexible and easier to get wrong.
- **Python** limits a `lambda` to a single expression. Python uses indentation for its blocks, and Guido van Rossum considered attempts to embed a block inside an expression to be unacceptably awkward. You write a named function with `def` instead. Python also favors list comprehensions such as `[x * 2 for x in items]` over `map` and `filter`.
- **Haskell** and **F#** go furthest. Functions are curried automatically, so supplying only the first argument gives you a new function.

## Tail calls

[Page 2](02-Functional-Programming.md#recursion-instead-of-loops) explained why deep recursion needs tail call optimization. Languages differ because the feature has a real cost: a reused stack frame disappears from the error report.

| Language | Choice |
| --- | --- |
| **Scheme** | Required by the language standard, because recursion is its basic way to loop |
| **Erlang, Elixir** | Guaranteed, because long-running processes loop by calling themselves |
| **Scala, Kotlin** | Only for a function that calls *itself* last. Scala turns it into a loop automatically, and `@tailrec` makes the compiler verify that. Kotlin does it when you mark the function `tailrec` |
| **Clojure** | Must be requested with `recur`, because the Java platform it runs on has no general support |
| **C#** | Not promised by the language, though the runtime sometimes does it |
| **Python** | Rejected. Guido van Rossum [argued](https://gvanrossum.github.io/neopythonic/tail-recursion-elimination.html) that it would harm stack traces, which help with debugging |

This shows a common pattern. A feature that is essential in one paradigm can be a poor trade in another. Python programmers have loops, so they would pay the cost and gain little.

## Summary table

This table gathers the choices described above. "Data by default" means what you get when you write the most ordinary code.

| Language | Leaning | Class inheritance | Data by default | Sum types |
| --- | --- | --- | --- | --- |
| **Smalltalk** | OOP | Single | Mutable | No |
| **Java** | OOP with FP features | Single | Mutable | Sealed types |
| **C#** | OOP with FP features | Single | Mutable | `closed` types and `union` |
| **C++** | Multi-paradigm | Multiple | Mutable | `std::variant` (library) |
| **Python** | Multi-paradigm | Multiple | Mutable | By convention, with type hints |
| **JavaScript** | Multi-paradigm | Single, through prototypes | Mutable | No |
| **Kotlin** | OOP and FP | Single, opt-in per class | Mutable. `val` fixes the variable, not the object it refers to | Sealed types |
| **Swift** | OOP and FP | Single, for classes only | `let` makes a struct immutable, but not a class instance | Enums |
| **Scala** | OOP and FP equally | Single, plus traits | Mutable objects, immutable collections | Enums and sealed types |
| **Go** | Procedural with interfaces | **None** | Mutable | **None** |
| **Rust** | Multi-paradigm | **None** | Immutable unless marked `mut` | Enums |
| **F#** | FP with OOP features | Single, discouraged | Immutable unless marked `mutable` | Discriminated unions |
| **Clojure** | FP | **None** | Immutable | By convention |
| **Elixir, Erlang** | FP | **None** | Immutable | By convention, with tagged tuples |
| **Haskell** | Purely functional | **None** | Immutable | Yes, central to the language |

"By convention" means that programmers follow the pattern, but the compiler has no closed list of cases to check against. A **tagged tuple** in Elixir or Erlang, for example, is a small group of values whose first item names the case, such as `{:ok, 70}` or `{:error, "not found"}`.

## The overall trend

The two paradigms have been moving toward each other:

- **Object-oriented languages adopted FP ideas.** Lambdas, map and filter, records, sum types, and pattern matching are now normal in Java, C#, Kotlin, and Swift.
- **Functional languages kept useful OOP ideas.** F# and OCaml have objects, and Scala is built on uniting the two.
- **Some newer languages skip inheritance.** Go and Rust have methods, interfaces or traits, and first-class functions, but no class inheritance. Others keep it with limits, as Kotlin and Swift do.

The ideas that proved widely useful are encapsulation, interfaces, and polymorphism from OOP, and first-class functions, convenient immutable data, and sum types from FP. As the table shows, most languages still make immutability a choice and not the default. The ideas that remain contested are deep inheritance on one side, and strict purity (no untracked side effects at all) on the other.

---

[← OOP and FP Guide](../README.md) | [← Comparing the Two](03-Comparing-OOP-and-FP.md)
