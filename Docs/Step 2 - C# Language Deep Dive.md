## 1. `ref`, `out`, `in` Parameters
 
**Core idea:** by default, C# passes arguments **by value** (a copy of the variable). `ref`, `out` and `in` pass **by reference**, so the method works with the caller's variable itself. They differ in their **contract**.
 
| Keyword | Caller must initialize before call? | Method must assign before returning? | Method may modify? | Typical use |
| --- | --- | --- | --- | --- |
| `ref` | ✅ Yes | ❌ No | ✅ Read + write | Modify an existing variable (swap, in-place update) |
| `out` | ❌ No | ✅ **Yes, on every path** | ✅ Write (must assign) | Method *produces* a value (`TryParse`) |
| `in` | ✅ Yes | ❌ No | ❌ Read-only | Avoid copying large structs |
 
> **Interview answer:** "`ref` is for an existing value the method reads and modifies. `out` is for a value the method must produce, like in `TryParse`. `in` is read-only reference access, mainly to avoid copying large structs. Normally I prefer plain parameters and return values (or tuples) because they're simpler."
 
```csharp
// ref: read + write
void Increment(ref int x) => x++;
int n = 5;
Increment(ref n);                 // n == 6 (n had to be initialized)
 
// out: produce a value
bool TryGetAge(string text, out int age)
{
    if (int.TryParse(text, out age) && age >= 0) return true;
    age = 0;                      // compiler forces assignment on every path
    return false;
}
 
if (TryGetAge("42", out var years))   // inline declaration (C# 7)
    Console.WriteLine(years);
 
int.TryParse("abc", out _);           // discard when you don't need the value
 
// in: read-only reference
public readonly struct Matrix4 { /* many fields */ }
double Trace(in Matrix4 m) { /* m cannot be reassigned or modified */ return 0; }
```
 
**Rules and details**
 
- The call site must also write `ref` / `out` (explicit intent). For `in` the keyword at the call site is **optional**.
- **Properties cannot be passed** by `ref`/`out`/`in` (they aren't variables). Fields, locals and array elements can.
- `async` methods and iterators (`yield`) **cannot** have `ref`/`out`/`in` parameters.
- Overloads may differ by `ref` vs `out` vs by-value from each other only in limited ways (you can't overload on `ref` vs `out` alone).
- For `in` with a **non-readonly struct**, the compiler may make a **defensive copy** to protect the struct from mutation, which defeats the purpose. Use `readonly struct` with `in`.
- Related: `ref` locals and `ref` returns (`ref int Find(int[] a)`), and `ref readonly`.
 
**The classic trap: reference types passed by value**
 
```csharp
void Mutate(Person p)        { p.Name = "X"; }            // caller SEES the change
void Reassign(Person p)      { p = new Person("New"); }   // caller does NOT see it
void Reassign(ref Person p)  { p = new Person("New"); }   // caller DOES see it
```
 
Passing a reference type by value copies the **reference**. You can mutate the object, but reassigning the parameter only changes the local copy. You need `ref` to change the caller's variable.
 
**Decision guide**
 
```text
Do I need special parameter semantics?
 ├─ No  → normal parameter / return value (or a tuple)
 └─ Yes → What do I need?
        ├─ Modify the caller's existing variable → ref
        ├─ Produce a value for the caller        → out
        └─ Read only, avoid copying a big struct → in
```
 
**Modern alternative to `out`:** return a tuple, `(bool ok, int age) TryGetAge(...)`, or a record. `out` still wins for the Try-pattern.
 
[Ref / Out / In example](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/RefOutInExample.cs)
 
---
 
## 2. Nullable Types: Value (`int?`) vs Reference (`string?`)
  
### 2.1 Nullable value types: `Nullable<T>` (C# 2)
 
Value types can't hold `null`; `Nullable<T>` (written `T?`) lets them.
 
```csharp
int? age = null;
 
age.HasValue;               // false
age.GetValueOrDefault();    // 0  (default(int)); or pass your own: GetValueOrDefault(18)
age ?? 18;                  // 18 (null-coalescing)
// age.Value                // ❌ throws InvalidOperationException when null
```
 
- Use cases: optional DB columns, "not provided yet", optional parameters/DTO fields.
- `.Value` is the direct access; it **throws** if null. `GetValueOrDefault()` returns `default(T)` (0 for numbers, `false` for bool).
- Boxing a nullable boxes either `null` or the underlying `T` (never a boxed `Nullable<T>`).
- A `struct` generic constraint does **not** accept `int?`.
 
### 2.2 Nullable reference types, NRT (C# 8)
 
Reference types **could always be null**. NRT is a **compile-time static analysis** feature: it adds *warnings* when you might dereference null. It does **not** change runtime behaviour; `string` and `string?` are the same CLR type.
 
```csharp
#nullable enable                  // or <Nullable>enable</Nullable> in .csproj (default in modern templates)
 
string name = null;               // ⚠️ warning: null assigned to non-nullable
string? nickname = null;          // ✅ explicitly nullable
 
Console.WriteLine(nickname.Length);          // ⚠️ possible null dereference
 
if (nickname is not null)
    Console.WriteLine(nickname.Length);      // ✅ flow analysis knows it's non-null
 
int len   = nickname?.Length ?? 0;           // null-conditional + null-coalescing
nickname ??= "guest";                        // assign if null
int forced = nickname!.Length;               // null-forgiving: "trust me" (use sparingly)
```
 
| Operator / feature | Meaning |
| --- | --- |
| `T?` on reference type | "May be null" annotation |
| `?.` | Null-conditional access |
| `??` / `??=` | Default if null / assign if null |
| `!` | Null-forgiving: suppress the warning (no runtime effect) |
| `[NotNullWhen(true)]`, `[MaybeNull]` … | Attributes to teach the analyzer about your APIs |
| `ArgumentNullException.ThrowIfNull(x)` | Runtime guard for public APIs |
 
> **Interview answer:** "`int?` is `Nullable<T>`, a real struct that adds null to a value type. Nullable reference types are a compiler feature from C# 8 that annotates intent and warns about possible null dereferences; there's no runtime difference between `string` and `string?`. I enable it project-wide and treat warnings as errors for new code."
 
**Traps**
 
- NRT warnings don't stop code from compiling or running (unless warnings are errors), and external data (JSON, DB, reflection) can still put `null` into "non-nullable" properties.
- `!` hides bugs, so don't use it to silence warnings reflexively.
- Don't confuse `?` on value types (changes the actual type) with `?` on reference types (annotation only).
 
[Nullable Reference Types example](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/NullableReferenceTypesExample.cs)
 
---
 
## 3. `record` vs `class` vs `struct`
 
> **Interview answer:** "A class is a reference type for objects with identity. A record (a `record class`) is also a reference type but gives value-based equality, `ToString`, deconstruction and `with` expressions for free, which suits immutable data like DTOs and events. A struct is a value type for small value-like data. A `record struct` combines value-type semantics with the record features."
 
```text
                     C# Types
                        │
          ┌─────────────┴─────────────┐
    Reference types               Value types
      │         │                      │
    class   record (class)          struct
                                       │
                                  record struct
```
 
`record` on its own means `record class`. Records came in **C# 9**; `record struct` in **C# 10**.
 
| Feature | `class` | `record` (class) | `struct` | `record struct` |
| --- | --- | --- | --- | --- |
| Kind | Reference | Reference | Value | Value |
| Identity-oriented | ✅ | Usually ❌ | ❌ | ❌ |
| `==` / `Equals` by default | Reference | **Value (members)** | `Equals` works by value but is slow (reflection-based); **`==` doesn't compile** unless you define it | **Value, generated, fast; `==` works** |
| Assignment copies | Reference | Reference | Value | Value |
| `with` expression | ❌ | ✅ | ✅ (C# 10) | ✅ |
| Inheritance | ✅ | ✅ (records only from records) | ❌ (no class inheritance, can implement interfaces) | ❌ (same) |
| Generated `ToString`, deconstruct | ❌ | ✅ (positional) | ❌ | ✅ (positional) |
| Typical mutability | Mutable | Often immutable | Prefer immutable | Prefer `readonly record struct` |
| Good for | Entities, services | DTOs, API models, commands, events | Small values (`Point`) | `Money`, `Coordinate` |
 
| Type | Use when | Example |
| --- | --- | --- |
| `class` | Identity, lifecycle, mutable/complex state, inheritance | `Customer`, `Order`, EF entities |
| `struct` | Small value where copying should create an independent value | `Point`, `Temperature` |
| `record` | Data-centric object where value equality helps; often immutable | DTOs, API responses, commands, events |
| `record struct` | Small value type needing record features | `Money`, `Coordinate` |
 
### Record features
 
```csharp
public record Person(string Name, int Age);        // positional record: ctor + init properties + Deconstruct
 
var p1 = new Person("Alice", 30);
var p2 = new Person("Alice", 30);
 
Console.WriteLine(p1 == p2);                       // True  (value equality)
Console.WriteLine(ReferenceEquals(p1, p2));        // False (still two objects)
Console.WriteLine(p1);                             // Person { Name = Alice, Age = 30 }
 
var p3 = p1 with { Name = "Bob" };                 // non-destructive mutation: a modified copy
var (name, age) = p1;                              // deconstruction (positional records)
```
 
**Details that interviewers probe**
 
1. **Immutable by convention, not by magic.** Positional records get `init`-only properties. A record with `{ get; set; }` properties is perfectly mutable.
2. **Equality is shallow.** It compares each member with `Equals`. If a member is a `List<T>`, two records with *different list objects holding the same items* are **not equal**.
3. **`with` makes a shallow copy** (via a compiler-generated copy constructor), then applies the initializers.
4. **Inheritance:** `record Student(string Name, int Age, string School) : Person(Name, Age);`. Equality also checks the runtime type, so a `Person` never equals a `Student`.
5. **`record struct`:** positional properties are *mutable* unless you write `readonly record struct`. Prefer the readonly form.
6. **Entities:** EF Core entities usually have identity and mutation, so a `class` is normally the better fit than a record, though records work for value objects.
 
```csharp
public readonly record struct Money(decimal Amount, string Currency);
```
 
**Class vs struct reminder:** structs are good for small (roughly ≤16 bytes), immutable, short-lived values. Large or frequently copied structs hurt performance.
 
[Type Kinds example](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/TypeKindsExample.cs)
 
---
 
## 4. Pattern Matching (`is`, `switch` expressions, `when`)
 
> **Interview answer:** "Pattern matching lets me test a value's type, constant value, shape or properties and extract parts of it in one expression. `is` tests a pattern, `switch` expressions map patterns to results, and `when` adds an extra boolean guard."
 
**Evolution (good to know, since interviewers ask "since which version?")**
 
| Version | Added |
| --- | --- |
| C# 7 | Type pattern (`is int n`), constant pattern, `case ... when`, `var` pattern |
| **C# 8** | **Switch expressions**, property patterns, tuple and positional patterns |
| C# 9 | Relational (`< >`), logical (`and`, `or`, `not`), `is not null`, parenthesized patterns |
| C# 10 | Extended property patterns (`Customer.IsVip: true`) |
| C# 11 | **List patterns** (`[1, 2, ..]`), slice patterns |
 
> ⚠️ Switch expressions are from **C# 8 (2019)**, not ".NET 10".
 
### Old vs new
 
```csharp
object value = 100;
 
// Old
if (value is int) { int number = (int)value; if (number > 50) Console.WriteLine("> 50"); }
 
// Pattern matching: test + cast + condition in one
if (value is int n && n > 50) Console.WriteLine("> 50");
```
 
### Switch statement with `when`
 
```csharp
switch (value)
{
    case int n when n > 50: Console.WriteLine("Greater than 50"); break;
    case int:               Console.WriteLine("50 or less");      break;
    default:                Console.WriteLine("Not an integer");  break;
}
```
 
### Switch expression
 
```csharp
string Describe(object o) => o switch
{
    null                  => "null",
    int n when n > 50     => "big int",
    int                   => "small int",
    string { Length: 0 }  => "empty string",      // property pattern
    string s              => $"string: {s}",
    _                     => "something else"     // discard = default arm
};
```
 
**Relational + logical patterns**
 
```csharp
string Category(int age) => age switch
{
    < 13               => "child",
    >= 13 and < 20     => "teen",
    >= 20 and < 65     => "adult",
    _                  => "senior"
};
```
 
**Property, tuple and list patterns**
 
```csharp
bool IsBigVipOrder(Order o) => o is { Total: > 1000, Customer.IsVip: true };
 
string Move((int x, int y) p) => p switch
{
    (0, 0)       => "origin",
    (_, 0)       => "on X axis",
    (0, _)       => "on Y axis",
    _            => "elsewhere"
};
 
int[] data = { 1, 2, 3, 4 };
if (data is [1, _, .., 4]) Console.WriteLine("starts with 1, ends with 4");
```
 
**Rules and traps**
 
- Switch expressions **return a value**, need **no `break`**, and have no fall-through.
- Arms are evaluated **top to bottom**; an unreachable arm (already covered above) is a compile error.
- If no arm matches, you get a warning (non-exhaustive) and a `SwitchExpressionException` at runtime. Add `_` or cover all cases.
- `is not null` is the idiomatic null check (it can't be fooled by an overloaded `==`).
- `when` works in both `switch` statements and expressions.
 
[Switch Expression example](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/SwitchExpressionExample.cs)
 
---
 
## 5. Generic Constraints
 
**Core idea:** generics let one class/method work with many types. A **constraint** (`where T : ...`) tells the compiler what a type argument must be or support, so you get **compile-time safety** and can use members of `T`.
 
```csharp
class Repository<T> where T : class, IEntity, new() { }
```
 
| Constraint | Meaning | Gives you |
| --- | --- | --- |
| `where T : struct` | Non-nullable **value type** (not `int?`) | Value semantics guaranteed |
| `where T : class` | **Reference type** (with NRT: non-nullable; `class?` allows null) | Null checks, reference semantics |
| `where T : notnull` | Non-nullable type (value or reference) | Safer dictionary keys, etc. |
| `where T : unmanaged` | Struct with no reference-type fields | Interop, `stackalloc`, `Span<T>` |
| `where T : new()` | Public **parameterless constructor** | `new T()` |
| `where T : BaseClass` | `T` is that class **or derives from it** | Access base members |
| `where T : IInterface` | `T` implements the interface | Call interface members |
| `where T : U` | `T` derives from another type parameter `U` | Relationship between type params |
| `where T : default` | Disambiguates overrides with unconstrained `T` | Rare |
| `where T : allows ref struct` | (C# 13) Permits `Span<T>`-like types as `T` | Modern high-performance generics |
 
**Ordering rule:** primary constraint first (`class` / `struct` / `notnull` / `unmanaged` / base class), then interfaces, then **`new()` last**.
 
```csharp
class ValueBox<T> where T : struct { public T Data { get; set; } }
 
class Factory<T> where T : class, new()
{
    public T Create() => new T();
}
 
interface IShape { void Draw(); }
 
class Renderer<T> where T : IShape
{
    public void Render(T shape) => shape.Draw();       // allowed because of the constraint
}
 
T Max<T>(T a, T b) where T : IComparable<T> => a.CompareTo(b) >= 0 ? a : b;
 
class Pair<T1, T2>
    where T1 : class
    where T2 : struct
{ /* each type parameter has its own where clause */ }
```
 
**Modern: generic math.** Static abstract interface members (C# 11) let you constrain on operators:
 
```csharp
T Sum<T>(IEnumerable<T> items) where T : INumber<T>
{
    T total = T.Zero;
    foreach (var i in items) total += i;
    return total;
}
```
 
**Variance (frequently asked alongside constraints)**
 
- **Covariance (`out T`)**: `IEnumerable<Dog>` can be used as `IEnumerable<Animal>` (read-only producers).
- **Contravariance (`in T`)**: `Action<Animal>` can be used as `Action<Dog>` (consumers).
- Works on **generic interfaces and delegates**, not classes.
 
**Why constraints matter:** without them, `T` is effectively `object`, so you can't call `CompareTo`, can't `new T()`, and can't rule out nulls.
 
> **Interview answer:** "Constraints specify what a type argument must be or implement, so the compiler can enforce it and let me use those members inside the generic code. I combine them, like `where T : class, IEntity, new()`, putting `new()` last."
 
[Generic Constraints example](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/GenericConstraintsExample.cs)
 
---
 
## 6. Delegates, Events, `Func` / `Action` / `Predicate`
 
### 6.1 Delegates
 
> A **delegate** is a **type-safe reference to a method**: it defines a signature, and any method with a matching signature can be assigned to it.
 
```csharp
public delegate int MathOp(int a, int b);     // declaration
 
int Add(int a, int b) => a + b;
 
MathOp op = Add;                              // method group conversion
Console.WriteLine(op(2, 3));                  // 5
op = (a, b) => a * b;                         // lambda
```
 
- Can point to **static or instance** methods; also lambdas and anonymous methods.
- Delegates are **immutable reference types** deriving from `System.MulticastDelegate`.
- They underpin **events**, **LINQ**, callbacks and async continuations.
 
**Multicast delegates**
 
```csharp
Action notify = () => Console.WriteLine("Email");
notify += () => Console.WriteLine("SMS");
notify += () => Console.WriteLine("Push");
notify();                  // runs all three, in the order added
notify -= somePreviouslyAddedHandler;
```
 
- `+=` adds, `-=` removes.
- If a multicast delegate **returns a value**, you only get the **last** method's result.
- If one handler throws, the rest **don't run** unless you invoke them individually (`GetInvocationList()`).
 
**Closure trap (classic)**
 
```csharp
var actions = new List<Action>();
for (int i = 0; i < 3; i++) actions.Add(() => Console.WriteLine(i));
actions.ForEach(a => a());      // prints 3 3 3: lambdas capture the VARIABLE i, not its value
// Fix: copy into a local inside the loop: int copy = i; ... Console.WriteLine(copy)
// (foreach loop variables are fresh per iteration since C# 5)
```
 
[Delegate example](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/DelegateExample.cs)
 
### 6.2 Events
 
> An **event** is a delegate-based notification mechanism that **restricts access**: outside code can only **subscribe (`+=`) and unsubscribe (`-=`)**; only the declaring class can **raise** it.
 
**Standard .NET pattern**
 
```csharp
public class OrderEventArgs : EventArgs
{
    public int OrderId { get; }
    public OrderEventArgs(int orderId) => OrderId = orderId;
}
 
public class OrderProcessor
{
    public event EventHandler<OrderEventArgs>? OrderCompleted;       // publisher
 
    protected virtual void OnOrderCompleted(OrderEventArgs e)
        => OrderCompleted?.Invoke(this, e);                           // null-safe raise
 
    public void Complete(int id)
    {
        // ... business logic ...
        OnOrderCompleted(new OrderEventArgs(id));
    }
}
 
var processor = new OrderProcessor();
processor.OrderCompleted += (sender, e) => Console.WriteLine($"Order {e.OrderId} done");   // subscriber
```
 
**Key points**
 
- Use `EventHandler` / `EventHandler<TEventArgs>` instead of custom delegates.
- Handler signature: `(object? sender, TEventArgs e)` returning `void`.
- Raise with `?.Invoke` to avoid `NullReferenceException` when no one subscribed.
- **Derived classes cannot raise the base's event directly.** That's why the pattern uses a `protected virtual OnXxx` method.
- **Memory leaks:** a long-lived publisher holds references to subscribers. Unsubscribe (`-=`) or the subscriber can't be garbage collected.
- Delegate vs event: a public delegate field lets outsiders invoke it and overwrite it with `=`. An `event` blocks both.
 
> **Interview answer:** "An event is an encapsulated delegate. It supports publisher/subscriber loose coupling, where subscribers can only add or remove handlers and only the publisher raises it."
 
[Event example](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/EventExample.cs)
 
### 6.3 `Func`, `Action`, `Predicate`: built-in delegates
 
Instead of declaring custom delegate types, use these:
 
| Delegate | Signature | Question it answers |
| --- | --- | --- |
| `Func<T, TResult>` | takes 0–16 inputs, **returns `TResult`** (the **last** type argument) | "Give me something back" |
| `Action<T>` | takes 0–16 inputs, returns **`void`** | "Do something" |
| `Predicate<T>` | `bool Predicate<T>(T obj)`, one input, returns `bool` | "Is this true?" |
 
```csharp
Func<Employee, decimal> salary   = e => e.BasicSalary + e.Bonus;     // returns a result
Func<decimal, decimal, decimal> total = (price, tax) => price + tax;
Action<string> log               = msg => Console.WriteLine(msg);     // no result
Action<string, DateTime> logAt   = (m, t) => Console.WriteLine($"{t}: {m}");
Predicate<Employee> isActive     = e => e.IsActive;                    // bool test
```
 
**`Predicate<T>` is not a "kind of `Func`".** It's a separate delegate type with the same *shape* as `Func<T, bool>`. The two are **not implicitly convertible** to each other.
 
```csharp
Func<int, bool> f = x => x > 10;
Predicate<int> p = f;                      // ❌ compile error
Predicate<int> ok = new Predicate<int>(f); // ✅ wrap explicitly
```
 
**Which one in real code?**
 
- **LINQ** uses `Func`: `Where(Func<T,bool>)`, `Select(Func<T,TResult>)`, `OrderBy(Func<T,TKey>)`, `Any`, `First`, `Sum`.
- `Predicate<T>` appears in **`List<T>`/`Array`** methods: `Find`, `FindAll`, `Exists`, `RemoveAll`, `TrueForAll`.
- `Action` appears in `List<T>.ForEach`, `Task.Run(Action)`, callbacks and notification hooks.
 
```csharp
var active = employees.Where(e => e.IsActive);          // Func<Employee,bool>
var names  = employees.Select(e => e.Name);             // Func<Employee,string>
employees.RemoveAll(e => !e.IsActive);                  // Predicate<Employee>
```
 
**Real-world design patterns with delegates (strategy via parameters)**
 
```csharp
void ProcessOrder(Order order, Action<string> logger)
{
    logger("Processing order...");          // caller decides how logging works
}
 
void ProcessPayment(Payment payment, Action<Payment> notify)
{
    // ... process ...
    notify(payment);                        // caller decides: email, SMS, console
}
 
Predicate<Employee> canGetBonus = e => e.PerformanceScore >= 80;   // swappable business rule
```
 
**Decision tree**
 
```text
What does my lambda do?
 ├─ Returns a value      → Func<...>
 ├─ Answers true/false   → Func<T,bool> (LINQ) or Predicate<T> (List<T>, explicit rule)
 └─ Returns nothing      → Action<...>
```
 
**Other facts**
 
- `async` equivalents: `Func<Task>`, `Func<Task<T>>`.
- `static` lambdas (C# 9) can't capture variables, which avoids accidental closures and allocations: `Func<int,int> sq = static x => x * x;`.
 
---
 
## 7. Extension Methods
 
> An extension method is a **static method** that is called **as if it were an instance method** of an existing type, without modifying that type or inheriting from it.
 
**Requirements**
 
- Defined in a **non-generic, non-nested static class**.
- Method is `static`; the **first parameter** is marked **`this`** and is the type being extended.
- The namespace must be imported (`using`) at the call site.
 
```csharp
public static class StringExtensions
{
    // Example 1: extend a built-in type
    public static int WordCount(this string text) =>
        string.IsNullOrWhiteSpace(text)
            ? 0
            : text.Split(' ', StringSplitOptions.RemoveEmptyEntries).Length;
}
 
Console.WriteLine("hello big world".WordCount());   // 3
```
 
```csharp
// Example 2: extend your own class (without touching its source)
public static class StudentExtensions
{
    public static string PrintResult(this Student s) =>
        s.Marks >= 40 ? $"{s.Name}: Pass" : $"{s.Name}: Fail";
}
 
// Example 3: extend an interface (every implementer gets the method)
public static class LoggerExtensions
{
    public static void LogError(this ILogger logger, string message) =>
        logger.Log($"ERROR: {message}");
}
```
 
**How LINQ works:** `Where`, `Select`, `OrderBy` and friends are extension methods on `IEnumerable<T>` in `System.Linq.Enumerable`. That is why you need `using System.Linq;`.
 
**Rules and traps**
 
- **Instance methods win.** If the type has a method with the same signature, the extension is never called.
- Extensions **cannot access private/protected members**; they only use the public API.
- They **cannot override** or replace existing methods.
- Calling on `null` is legal until the method dereferences it, so extensions often include null-handling (`this string? s`).
- Overuse hurts discoverability and can cause naming collisions.
- It's **static dispatch**, not polymorphism. Extension methods are not virtual.
- **C# 14** adds `extension` blocks, which also allow extension *properties* and static members. The classic `this` syntax remains fully valid.
 
**Good uses:** fluent helpers, LINQ-style operators, DI registration (`services.AddMyFeature()`), adding functionality to types you don't own (including sealed ones like `string`).
 
> **Interview answer:** "Extension methods are static methods with a `this` first parameter that I can call like instance methods. They add behaviour without modifying or inheriting the type. They're resolved at compile time, can only use the public API, and instance methods take precedence."
 
[Extension Methods example](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/ExtensionMethodsExample.cs)
 
---
 
## 8. `Span<T>` and `Memory<T>`
 
**Core idea:** a **view** (window) over contiguous memory, with **no copying and no allocation of its own**. Used to slice and process data (arrays, strings, stack memory, native memory) without creating new arrays/strings.
 
> **Where they come from:** `Span<T>`/`Memory<T>` are types in `System` (.NET Core 2.1 / `System.Memory`). **C# 7.2** introduced the language support (`ref struct` and safe-by-ref rules) that makes them possible. Your original note said they were "introduced in C# 7.2". That's the language feature, not the types.
 
**Contiguous memory:** elements sit side by side with no gaps.
 
```text
int[] numbers = { 10, 20, 30, 40 };
 
┌──────┬──────┬──────┬──────┐
│  10  │  20  │  30  │  40  │
└──────┴──────┴──────┴──────┘
 1000   1004   1008   1012      (illustrative addresses; int = 4 bytes)
```
 
### The problem
 
```csharp
byte[] data = GetData();
byte[] part1 = data[0..100];     // ❌ array range = NEW array + copy
```
 
Slicing arrays or `string.Substring` allocates and copies. In hot paths (parsing, networking, serialization), that means GC pressure and CPU time.
 
```csharp
Span<byte> part1 = data.AsSpan(0, 100);    // ✅ a view: no new array, no copy
Span<byte> part2 = data.AsSpan(100, 100);
```
 
### `Span<T>`
 
```csharp
int[] numbers = { 10, 20, 30, 40, 50 };
Span<int> span = numbers.AsSpan(1, 3);     // views 20, 30, 40
 
span[0] = 99;                              // writes THROUGH to the array
Console.WriteLine(numbers[1]);             // 99
 
Span<byte> buffer = stackalloc byte[256];  // stack memory, no GC allocation
```
 
- A **`ref struct`**: it may only live on the **stack**.
- It can point to heap arrays, stack memory or native memory. The *span itself* is the stack-only part.
- Doesn't own the data; it's just a window.
 
### `ReadOnlySpan<T>`
 
```csharp
ReadOnlySpan<char> text = "Hello World".AsSpan();
// text[0] = 'X';                           // ❌ read-only
 
void Parse(ReadOnlySpan<char> input) { /* promises not to modify */ }
```
 
```csharp
string input = "123456789";
string a = input.Substring(0, 3);                 // allocates a new string
ReadOnlySpan<char> b = input.AsSpan(0, 3);        // no allocation
int value = int.Parse(b);                         // parsing APIs accept ReadOnlySpan<char>
```
 
### `Memory<T>`
 
A **heap-friendly** version: it can be stored in fields, captured, and used across `await`.
 
```csharp
Memory<byte> buffer = new byte[4096];
int read = await stream.ReadAsync(buffer);        // async APIs take Memory<byte>
 
Span<byte> data = buffer.Span.Slice(0, read);     // get a Span for fast synchronous work
Process(data);
```
 
### `Span<T>` vs `Memory<T>`
 
| | `Span<T>` | `Memory<T>` |
| --- | --- | --- |
| Kind | `ref struct` (stack-only) | Normal `struct` |
| Store in class field | ❌ | ✅ |
| Use across `await` / `yield` | ❌ | ✅ |
| Capture in lambda / box | ❌ | ✅ |
| Allocation of the view itself | None | None |
| Convert | n/a | `.Span` gives a `Span<T>` |
| Best for | Synchronous, hot-path processing | Async I/O, storage between calls |
 
```text
Async world → Memory<byte> → await → .Span → Span<byte> → fast synchronous processing
```
 
**Remember**
 
- Spans **do not automatically make code faster.** The win comes from **avoiding allocations and copies**. If that isn't your bottleneck, spans add complexity for little benefit.
- Great for: JSON/HTTP parsing, serialization, protocol handling, file/network buffers, string slicing.
- Lifetime caution: don't use a span over a buffer that gets returned to a pool or modified elsewhere.
- Related tools: `ArrayPool<T>`, `stackalloc`, `System.Buffers`, `IMemoryOwner<T>`.
- **C# 14** adds more implicit conversions between arrays, `Span<T>` and `ReadOnlySpan<T>`, making spans easier to use.
 
> **Interview answer:** "`Span<T>` is a stack-only, allocation-free view over contiguous memory, good for synchronous high-performance slicing and parsing. `Memory<T>` is the heap-friendly counterpart that can be stored and used across awaits; I call `.Span` on it when I need to process the data."
 
---
 
## 9. `init`-only Properties and `required` Members
 
### `init` (C# 9)
 
A property with an **`init` accessor** can be assigned **only during object initialization**. It gives you **immutability after construction** without writing constructors for everything.
 
```csharp
public class Employee
{
    public string Name { get; init; }
}
 
var e = new Employee { Name = "Swapnil" };   // ✅ object initializer
// e.Name = "Rahul";                         // ❌ compile error after initialization
```
 
**Where `init` can be assigned:** object initializers, constructors, `with` expressions, and other `init` accessors in the same type.
 
**Note:** immutability is **shallow**. An `init` property holding a `List<T>` still lets you modify the list's contents.
 
### `required` (C# 11)
 
`required` forces the **caller** to set the member in the object initializer, or the code doesn't compile.
 
```csharp
public class Employee
{
    public required string Name { get; init; }
    public int Age { get; init; }
}
 
var ok  = new Employee { Name = "Swapnil" };   // ✅
// var bad = new Employee();                   // ❌ Name is required
```
 
**`required` and `init` are independent.** The most important table to remember:
 
| Declaration | Must provide at creation? | Can change later? |
| --- | :---: | :---: |
| `string Name { get; set; }` | ❌ | ✅ |
| `string Name { get; init; }` | ❌ | ❌ |
| `required string Name { get; set; }` | ✅ | ✅ |
| `required string Name { get; init; }` | ✅ | ❌ |
 
> Your original quote, "You MUST provide Name when creating the object, and once created, you CANNOT change it", describes only the **last row** (`required` + `init`). `init` alone doesn't force you to provide a value.
 
**More details**
 
- `required` works on properties and fields; derived types must also satisfy inherited required members.
- If a **constructor** sets all required members, mark it `[SetsRequiredMembers]` so callers aren't forced to repeat them.
- `init` works on classes, structs and records (positional records generate `init` properties).
- Serializers (e.g. System.Text.Json) honour `init` and `required`.
 
**Related reminder (encapsulation):** `get`/`set` let you control how data is read and changed rather than exposing public fields. `private set` (class controls changes), `init` (set once at creation) and `readonly` fields (set in constructor) are the three "limited mutation" tools.
 
> **Interview answer:** "`init` makes a property settable only during initialization, so the object is effectively immutable afterwards. `required` makes the caller supply it. They solve different problems, and I often combine them for DTOs and domain value objects."
 
---
 
## 10. Rapid-Fire Interview Q&A
 
1. **`ref` vs `out`?** `ref` must be initialized before the call; `out` needn't be, but the method must assign it on every path.
2. **Can a property be passed as `ref`?** No. Properties aren't variables.
3. **Why use `in`?** Read-only reference to avoid copying large structs; use `readonly struct` to avoid defensive copies.
4. **Pass a class to a method by value: can the caller see changes?** Mutations yes; reassigning the parameter no (needs `ref`).
5. **`int?` vs `string?`?** `Nullable<int>` is a real type; `string?` is an annotation checked only at compile time.
6. **Does NRT prevent `NullReferenceException` at runtime?** No, it only warns at compile time.
7. **What does `!` do?** Suppresses a nullable warning; no runtime effect.
8. **Record vs class?** Value-based equality, `with`, generated `ToString`/deconstruct vs reference equality.
9. **Are records immutable?** Not inherently; positional ones use `init`, but you can declare `set`.
10. **Is record equality deep?** No, it's member-wise using each member's `Equals`.
11. **What's a `record struct`?** Value type with record features. Use `readonly record struct` for immutability.
12. **Since when do switch expressions exist?** C# 8.
13. **What does `when` do?** Adds a boolean guard to a pattern/case.
14. **What happens if no switch-expression arm matches?** `SwitchExpressionException` (and a compiler warning).
15. **Why `where T : new()` last?** Constraint ordering rule: primary → interfaces → `new()`.
16. **Does `where T : struct` accept `int?`?** No.
17. **`Func` vs `Predicate`?** Separate delegate types; `Func<T,bool>` is what LINQ uses, `Predicate<T>` appears in `List<T>` APIs.
18. **Multicast delegate with return value?** You get the last handler's result.
19. **Delegate vs event?** Event restricts external code to `+=`/`-=`; only the publisher raises it.
20. **Can a derived class raise its base class's event?** Not directly; it calls the protected `OnXxx` method.
21. **Extension method vs instance method with same signature?** The instance method wins.
22. **Can extension methods access private members?** No.
23. **Why is `Span<T>` a `ref struct`?** So it can safely point at stack memory; the cost is it can't be a field, captured, boxed, or cross `await`.
24. **`Span<T>` vs `Memory<T>`?** Sync, stack-only vs async-friendly, storable.
25. **`init` vs `required`?** `init` = set once at creation; `required` = caller must set it.
 
---
 
## 11. Common Traps
 
- Describing `Nullable<T>` when asked about **nullable reference types**.
- Saying switch expressions arrived with ".NET 10".
- Claiming records are "always immutable" or that equality is "deep".
- Using `==` on structs without defining it (doesn't compile) and assuming default struct equality is fast.
- Calling `Predicate<T>` "a special `Func`".
- Forgetting to **unsubscribe** from events (memory leaks).
- The `for`-loop closure capturing `i`.
- Thinking `Span<T>` is automatically faster.
- Mixing up `required` and `init`.
- Using `in` on a mutable struct and getting hidden defensive copies.
 
---
 
## 12. Quick Cheat Sheet
 
```text
ref / out / in      → by-reference passing; read+write / must-assign / read-only
int? vs string?     → Nullable<T> struct       vs compile-time annotation (C# 8)
record              → reference type, value equality, with, ToString, deconstruct
record struct       → value type + record features (readonly recommended)
switch expression   → C# 8; returns value; arms top→bottom; _ = default
pattern additions   → relational/logical (C# 9), list patterns (C# 11)
generic constraint  → struct | class | notnull | unmanaged | new() (last) | base | interface
Func / Action / Predicate → returns T / returns void / returns bool
event               → delegate with restricted access (subscribe/unsubscribe only)
extension method    → static + this first param; instance methods win
Span<T>             → stack-only view, sync, no alloc
Memory<T>           → heap-friendly view, async-safe, .Span to process
init / required     → set-once / must-provide (independent)
```
 
---