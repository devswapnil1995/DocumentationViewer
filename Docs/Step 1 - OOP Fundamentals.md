
## 1. OOP and the Four Pillars
 
**OOP (Object-Oriented Programming)** models software as **objects** that combine **data (state)** and **behaviour (methods)**.
 
Why it matters: reusability, maintainability, scalability, testability. The "don't repeat yourself" idea is called **DRY**. It is a general design principle that OOP supports, not the definition of OOP.
 
> **Interview answer:** "OOP organizes code around objects that bundle state and behaviour. Its four pillars are abstraction, encapsulation, inheritance and polymorphism, and together they give modular, reusable, maintainable code."
 
### 1.1 Abstraction: *what*, not *how*
 
- Expose only what is essential; hide implementation detail.
- Achieved in C# through **abstract classes** and **interfaces**.
- Real-life: a car's steering wheel, a TV remote, a payment screen (UPI / card / net banking) where the caller doesn't care how each is processed.
 
```csharp
public interface IPaymentService
{
    void Pay(decimal amount);
}
 
public class UpiPayment : IPaymentService
{
    public void Pay(decimal amount) => Console.WriteLine($"UPI paid {amount}");
}
 
public class CardPayment : IPaymentService
{
    public void Pay(decimal amount) => Console.WriteLine($"Card paid {amount}");
}
```
 
The caller depends on `IPaymentService` and never on how UPI or card works. That is abstraction.
 
[Abstraction & Encapsulation example](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/AbstractionEncapsulationBasicExample.cs)
 
### 1.2 Encapsulation: protect the state
 
- Bundle data and the methods that operate on it in one unit (the class) and **control access** to that data.
- Also called **data hiding**.
- Tools: access modifiers, properties, methods, `private set`, `readonly`.
 
```csharp
public class BankAccount
{
    private decimal _balance;               // hidden state
 
    public decimal Balance => _balance;     // read-only exposure
 
    public void Deposit(decimal amount)
    {
        if (amount <= 0) throw new ArgumentException("Amount must be positive.");
        _balance += amount;
    }
 
    public void Withdraw(decimal amount)
    {
        if (amount > _balance) throw new InvalidOperationException("Insufficient funds.");
        _balance -= amount;
    }
}
```
 
Benefits: protects data, enforces business rules in one place, prevents accidental modification, lets you change internals without breaking callers.
 
### 1.3 Abstraction vs Encapsulation
 
| Aspect | Abstraction | Encapsulation |
| --- | --- | --- |
| Goal | Hide **complexity** (design level) | Hide **state** and protect it (implementation level) |
| Question answered | *What* does it do? | *How* is the data protected? |
| Achieved by | Abstract classes, interfaces | Access modifiers, properties, methods |
| Example | `ILogger.Log()`: you know logging exists, not how | `_balance` is private, exposed via `Deposit()` |
 
> **One-liner:** Abstraction hides *complexity*; encapsulation hides *data*.
 
### 1.4 Inheritance: "is-a" reuse
 
A derived class acquires members of a base class, so common logic lives in one place.
 
| Type | Meaning | C# support |
| --- | --- | --- |
| Single | One parent, one child | ✅ |
| Multilevel | A → B → C | ✅ |
| Hierarchical | One parent, many children (`Animal` → `Dog`, `Bird`) | ✅ |
| Multiple (classes) | A child with two parent classes | ❌ Not allowed |
| Multiple (interfaces) | A class implements many interfaces | ✅ |
 
Key rules:
 
- A class has **one** base class but can implement **many** interfaces.
- Every class ultimately derives from `System.Object`.
- `private` members are not accessible in the derived class. `protected` ones are.
- Constructors are **not inherited**; use `base(...)` to call the parent's.
 
[Inheritance example](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/InheritanceExample.cs)
 
### 1.5 Polymorphism: one name, many forms
 
**Compile-time (static) polymorphism** is resolved by the compiler.
 
- Method overloading: same name, different parameter list. The return type alone does not distinguish overloads.
- Operator overloading and generics are also compile-time mechanisms.
- No inheritance needed.
 
**Runtime (dynamic) polymorphism** is resolved by the CLR based on the **actual object type**.
 
- Method overriding: `virtual` in the base class, `override` in the derived class, with the same signature.
- Requires inheritance (or interface implementation).
 
```csharp
public class Shape
{
    public virtual double Area() => 0;
}
 
public class Circle : Shape
{
    public double R { get; init; }
    public override double Area() => Math.PI * R * R;
}
 
public class Rect : Shape
{
    public double W { get; init; }
    public double H { get; init; }
    public override double Area() => W * H;
}
 
Shape s = new Circle { R = 2 };   // base reference, derived object
Console.WriteLine(s.Area());      // Circle.Area() runs (runtime decision)
```
 
**Rule:** a **base-type reference can hold a derived object**, but not the other way around without a cast.
 
Where you use this in real projects:
 
1. **Method parameters:** `void Process(Shape s)` accepts any derived shape.
2. **Collections:** `List<Shape>` holds circles, rectangles and so on.
3. **Dependency Injection:** `Service(IRepository repo)` works with any implementation.
 
**`override` vs `new` (method hiding)**
 
```csharp
class A { public virtual void Show() => Console.WriteLine("A"); }
class B : A { public override void Show() => Console.WriteLine("B"); }
class C : A { public new void Show() => Console.WriteLine("C"); }
 
A x = new B(); x.Show();   // B  (override: runtime type decides)
A y = new C(); y.Show();   // A  (new: reference type decides)
```
 
> **Interview answer:** "Overloading is compile-time: same name, different signatures. Overriding is runtime: a derived class changes a virtual method, and the CLR picks the implementation from the actual object type."
 
[Overloading](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/MethodOverloadingExample.cs) · [Overriding](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/MethodOverridingExample.cs)
 
---
 
## 2. Abstract Class vs Interface
 
### Abstract class
 
- Declared with `abstract`; **cannot be instantiated**.
- May contain abstract members (no body), concrete members, fields, constructors, properties and any access modifiers.
- Abstract members **must** be overridden by non-abstract derived classes.
- Its constructor runs when a derived object is created (via `base(...)`).
- A class can inherit **only one** abstract (or any) class.
 
### Interface
 
- A **contract**: what a type can do, not how.
- Members are implicitly `public` and `abstract`: methods, properties, events, indexers.
- **No instance fields, no instance constructors.**
- A class can implement **many** interfaces.
- Since **C# 8**: default interface methods, plus static members (extended in C# 11 with static abstract members). Their main purpose is evolving an interface without breaking existing implementers.
 
```csharp
public interface IFlyer { void Fly(); }
public interface ISwimmer { void Swim(); }
 
public class Duck : IFlyer, ISwimmer
{
    public void Fly()  => Console.WriteLine("Flying");
    public void Swim() => Console.WriteLine("Swimming");
}
```
 
**Explicit interface implementation** resolves name clashes:
 
```csharp
interface IA { void Run(); }
interface IB { void Run(); }
 
class Demo : IA, IB
{
    void IA.Run() => Console.WriteLine("IA.Run");
    void IB.Run() => Console.WriteLine("IB.Run");
}
 
var d = new Demo();
((IA)d).Run();   // must cast to the interface
```
 
| Feature | Abstract class | Interface |
| --- | --- | --- |
| Instantiate | ❌ | ❌ |
| Multiple inheritance | ❌ (one base class) | ✅ |
| Fields | ✅ | ❌ (instance) |
| Constructors | ✅ | ❌ |
| Implementation | Allowed freely | Only default interface methods (C# 8+) |
| Access modifiers on members | Any | Public by default |
| Relationship | **Is-a** | **Can-do** / capability |
| Best for | Shared base behaviour and state | Contracts, DI, loose coupling, testability |
 
**Choose abstract class when:** types share state and common code, and you want to force some overrides.
**Choose interface when:** unrelated types must satisfy the same contract, you need multiple "inheritance", or you want mockable dependencies.
 
> **Interview answer:** "An abstract class is a partially implemented base for related types. An interface is a pure contract any type can adopt. I default to interfaces for dependencies and abstract classes when sharing real state and behaviour."
 
[Abstract class example](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/AbstractClassExample.cs) · [Interface example](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/InterfaceExample.cs)
 
---
 
## 3. Sealed Classes and Methods
 
| `sealed class` | `sealed override` method |
| --- | --- |
| Cannot be inherited | Cannot be overridden **further** |
| `sealed class A { }` | `public sealed override void Show()` |
| Can still be instantiated | The class itself can still be inherited |
| Stops the inheritance chain | Stops the override chain |
 
```csharp
public class Base { public virtual void Show() { } }
 
public class Mid : Base
{
    public sealed override void Show() { }   // last override allowed
}
 
public class Leaf : Mid
{
    // public override void Show() { }       // ❌ compile error
}
```
 
Why seal? Security, design intent, and a possible small performance gain from devirtualization. Examples in the framework: `string` is sealed; structs are implicitly sealed.
 
**Traps**
 
- `sealed` on a method is only legal together with `override`.
- Sealed ≠ static. A sealed class can be instantiated.
 
[Sealed example](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/SealedClassMethodExample.cs)
 
---
 
## 4. Static vs Instance Members
 
- **Static** members belong to the **type**: one copy, accessed by `TypeName.Member`.
- **Instance** members belong to an **object**: each object has its own copy, accessed through a reference.
 
| | Static | Instance |
| --- | --- | --- |
| Belongs to | Type | Object |
| Call via | `ClassName.Method()` | `obj.Method()` |
| `this` available | ❌ | ✅ |
| Can touch instance members directly | ❌ | ✅ (and static ones) |
| Memory | One copy per type | One copy per object |
 
**Static class rules**
 
- Cannot be instantiated; contains only static members.
- Implicitly sealed and abstract: it can't be inherited or derived, and you can't add those modifiers yourself.
- Always derives from `object`; cannot implement interfaces.
- Can be generic only through its members (generic methods) or as `static class X<T>`.
- Typical: `Math`, `Console`, `File`, extension-method holders.
 
**Static constructor**
 
- No access modifier, no parameters, can't be called manually.
- Runs **once**, automatically, before the first instance is created or any static member is accessed.
 
```csharp
public class Counter
{
    public static int Total;      // shared by all instances
    public int Mine;              // per object
 
    static Counter() => Console.WriteLine("Static ctor runs once");
    public Counter() { Total++; Mine++; }
}
```
 
**Static or normal? How to answer**
 
1. Ask: do we need multiple instances? Does it hold per-instance state? Is it a utility or an entity?
2. Static fits stateless utilities (math helpers, validators, constants). Normal classes fit entities and services (`User`, `Order`, `Repository`).
3. Static dependencies are hard to mock and bypass DI, which hurts testability.
 
> A static member is accessed through the class name. The class itself doesn't have to be static; an instance is required only for non-static members.
 
**Trap:** don't claim "static is faster" as a reason to use it. Any difference is negligible; choose on design.
 
[Static vs Instance example](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/StaticVsInstanceExample.cs)
 
---
 
## 5. Static Class vs Singleton
 
> Static class = no object, type-level utility. Singleton = exactly one object shared across the app.
 
| | Static class | Singleton |
| --- | --- | --- |
| Instance | ❌ None | ✅ Exactly one |
| Implements interfaces | ❌ | ✅ |
| Inheritance / polymorphism | ❌ | ✅ (if not sealed) |
| Holds state | Only static state | ✅ Instance state |
| Dependency Injection | ❌ Hard to inject or mock | ✅ `AddSingleton<T>()` |
| Lazy init / lifetime control | Limited | ✅ |
| Typical use | Pure helpers | Config, cache, shared services |
 
**Manual thread-safe Singleton**
 
```csharp
public sealed class AppConfiguration
{
    private static readonly Lazy<AppConfiguration> _instance =
        new(() => new AppConfiguration());   // Lazy<T> is thread-safe by default
 
    private AppConfiguration() { }
 
    public static AppConfiguration Instance => _instance.Value;
    public string Environment { get; set; } = "Dev";
}
```
 
**In real ASP.NET Core you usually let DI manage it:**
 
```csharp
builder.Services.AddSingleton<IAppConfig, AppConfig>();
```
 
The other lifetimes are `AddScoped` (one per request) and `AddTransient` (new each time).
 
**Pitfalls**
 
- Hand-written singletons are global state: hard to test, hidden dependencies.
- A singleton with mutable state must be **thread-safe**.
- Never inject a scoped service into a singleton (captive dependency).
 
---
 
## 6. Constructors
 
> A constructor is a special member invoked when an object is created. It has the same name as the class and **no return type**.
 
| Type | Purpose |
| --- | --- |
| Default | No parameters; the compiler supplies one **only if you declare no constructor** |
| Parameterized | Takes arguments to initialize state |
| Static | Initializes static members, runs once, no access modifier |
| Private | Blocks outside instantiation (Singleton, factory methods, static-only helpers) |
| Copy | **Not built into C#.** You write one manually, or use `with` on records |
 
```csharp
public class Employee
{
    public string Name { get; }
    public int Age { get; }
 
    public Employee() : this("Unknown", 0) { }          // constructor chaining
    public Employee(string name, int age)
    {
        Name = name;
        Age = age;
    }
 
    public Employee(Employee other) : this(other.Name, other.Age) { }   // manual copy ctor
}
```
 
**Execution order when creating a derived object**
 
1. Derived field initializers
2. Base constructor
3. Derived constructor body
 
```csharp
public class Manager : Employee
{
    public Manager(string n, int a) : base(n, a) { }
}
```
 
**Modern syntax (C# 12): primary constructors**
 
```csharp
public class Service(IRepository repo)
{
    public void Run() => repo.Save();
}
```
 
**Traps**
 
- If you declare *any* constructor, the implicit default is gone.
- Constructors can't be `virtual`, `abstract` or inherited.
- Abstract classes can have constructors; interfaces can't have instance ones.
- Avoid calling virtual methods in a constructor: the derived override may run before the derived state is ready.
 
[Constructor example](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/ConstructorExample.cs)
 
---
 
## 7. Access Modifiers
 
| Modifier | Accessible from |
| --- | --- |
| `public` | Anywhere |
| `private` | Same class/struct only |
| `protected` | Same class **and derived classes** (any assembly) |
| `internal` | Same assembly only |
| `protected internal` | Same assembly **OR** derived classes anywhere |
| `private protected` | Same class **or derived classes within the same assembly** (C# 7.2+) |
 
**Defaults**
 
- Top-level types: `internal`.
- Class and struct members: `private`.
- Interface members: `public`.
- Enum members: `public`.
- Namespaces: no modifiers allowed.
 
**Memory trick:** `protected internal` = *OR* (wider). `private protected` = *AND* (narrower).
 
[Access modifiers example](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/AccessModifiersExample.cs)
 
---
 
## 8. Fields, Properties, `readonly`, `const`
 
**Field:** a variable declared in a class (the storage). **Property:** a member that provides controlled read/write access to that storage. Don't say "a property is just a variable".
 
```csharp
public class Product
{
    private decimal _price;                 // field
 
    public decimal Price                    // property with validation
    {
        get => _price;
        set
        {
            if (value < 0) throw new ArgumentException("Price cannot be negative.");
            _price = value;
        }
    }
 
    public int Id { get; private set; }     // readable outside, settable inside only
    public string Name { get; init; } = ""; // settable only during object initialization
    public required string Sku { get; init; } // C# 11: caller must set it
}
```
 
| Keyword | Assigned when | Notes |
| --- | --- | --- |
| `const` | Compile time | Implicitly static; only primitives, strings, null |
| `readonly` | Declaration or constructor | Runtime constant; any type; per instance (or `static readonly`) |
| `init` | Declaration, constructor or object initializer | Immutable-after-creation properties |
 
**Trap:** `readonly` on a reference-type field means the **reference** can't change, but the object's contents still can.
 
**Modern note:** C# 14 adds the `field` keyword to write property logic without declaring a backing field. Check your target framework before using it.
 
---
 
## 9. Composition
 
> Composition = a class **contains** another object ("has-a"). Inheritance = "is-a".
 
```csharp
public class Engine { public void Start() => Console.WriteLine("Engine on"); }
 
public class Car
{
    private readonly Engine _engine = new();   // Car HAS-A Engine
    public void Start() => _engine.Start();
}
```
 
**Relationship spectrum**
 
| Term | Meaning | Lifetime |
| --- | --- | --- |
| Association | Objects know / use each other | Independent |
| Aggregation | "Has-a" with a weak owner (`Team` has `Player`s) | Parts outlive the whole |
| **Composition** | "Has-a" with a strong owner (`House` has `Room`s) | Parts die with the whole |
 
| | Inheritance | Composition |
| --- | --- | --- |
| Relationship | Is-a | Has-a / uses-a |
| Coupling | High | Lower |
| Behaviour change at runtime | Hard | Easy (swap the component) |
| Typical | `Dog : Animal` | `Car` has `Engine` |
| Best for | Stable hierarchy, true is-a | Changeable behaviour |
 
> **Interview answer:** "I prefer composition over inheritance because it gives lower coupling and lets behaviour change independently. I use inheritance only for a genuine is-a relationship where I need polymorphism, such as `Manager` and `Developer` being `Employee`s. Inheriting purely for code reuse creates fragile hierarchies."
 
[Composition example](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/CompositionExample.cs)
 
---
 
## 10. Value Types vs Reference Types
 
- **Value types** hold the actual data; assignment **copies the value**. Examples: `int`, `bool`, `double`, `char`, `struct`, `enum`, `DateTime`.
- **Reference types** hold a **reference** to an object; assignment copies the reference, so two variables can point to the same object. Examples: `class`, `interface`, `delegate`, `array`, `string`, `object`.
 
```csharp
int a = 5; int b = a; b = 10;          // a is still 5
 
var p1 = new Person { Name = "A" };
var p2 = p1; p2.Name = "B";            // p1.Name is also "B"
```
 
| Concept | Value type | Reference type |
| --- | --- | --- |
| Variable holds | The value | A reference |
| Assignment | Copy of value | Copy of reference |
| `null` | Not by default (use `int?`, i.e. `Nullable<T>`) | Yes |
| Inheritance | Implicitly derives from `System.ValueType`; can implement interfaces; can't be inherited | Full class inheritance |
| Default equality | Value-based | Reference-based (unless overridden) |
| Typical use | Small, immutable-like data | Entities with identity and behaviour |
 
**Do not say "value types live on the stack, reference types on the heap."** That is an implementation detail and often false: a struct field inside a class lives on the heap, and locals may be enregistered or captured. Say **value semantics vs reference semantics**.
 
`string` is a reference type with value-like behaviour: it is immutable and `==` compares content.
 
**Class vs struct:** choose a struct for small (roughly ≤16 bytes), immutable, short-lived values. Choose a class otherwise. Records give value-based equality (`record` for reference, `record struct` for value).
 
---
 
## 11. Boxing and Unboxing
 
- **Boxing:** converting a value type to `object` (or an interface it implements). The value is **copied into a new heap object**. Implicit.
- **Unboxing:** extracting the value type back from the object. **Explicit cast** required.
 
```csharp
int num = 23;
object obj = num;      // boxing   (allocation + copy)
int i = (int)obj;      // unboxing (type check + copy)
```
 
**Classic trap**
 
```csharp
object o = 5;          // boxed int
long l = (long)o;      // ❌ InvalidCastException, since the box holds an int, not a long
long ok = (int)o;      // ✅ unbox to int, then widen
```
 
You must unbox to the **exact original type**.
 
**Why it matters**
 
- Each boxing allocates on the heap, which adds GC pressure and costs performance in hot paths.
- Common sources: non-generic collections (`ArrayList`), `string.Format` with value types in older code, casting a struct to an interface, `object` parameters.
- Fix: use **generics** (`List<int>`, `Dictionary<K,V>`) and generic constraints.
 
> **Interview answer:** "Boxing wraps a value type in a heap object so it can be treated as `object`; unboxing is the explicit cast back. It allocates and copies, so I avoid it in performance-sensitive code by using generics."
 
[Boxing example](https://github.com/devswapnil1995/TopicDemoApp/blob/main/Modules/BoxingUnboxingExample.cs)
 
---
 
## 12. `string` vs `StringBuilder`
 
| | `string` | `StringBuilder` |
| --- | --- | --- |
| Mutability | **Immutable** | **Mutable** |
| Change creates | A new object | Modifies an internal buffer |
| Namespace | `System` | `System.Text` |
| Best for | Fixed text, few concatenations | Many/repeated modifications, loops |
| Thread safety | Immutable, so safe to share | Not thread-safe |
 
```csharp
// ❌ O(n²)-style copying in a big loop
string result = "";
for (int i = 0; i < 10000; i++) result += i;
 
// ✅ Amortized appends
var sb = new StringBuilder();
for (int i = 0; i < 10000; i++) sb.Append(i);
string final = sb.ToString();
```
 
**Use `string` when:** small, simple concatenations (`firstName + " " + lastName`) or interpolation (`$"{a} {b}"`). The compiler optimizes these.
 
**Use `StringBuilder` when:** concatenating in loops or building large output (reports, CSV, HTML, SQL).
 
**Related facts**
 
- **String interning:** identical literals can share one object.
- `string.Join` / `string.Concat` are often better than manual loops for collections.
- `StringBuilder` can be given an initial capacity (`new StringBuilder(1024)`) to reduce reallocations.
- Never claim "`+` is always slow". The real question is: *am I repeatedly modifying a string in a loop?*
 
---
 
## 13. Rapid-Fire Interview Q&A
 
1. **Can we create an object of an abstract class?** No, but a derived class object can be held in an abstract-type reference.
2. **Can an abstract class have a constructor?** Yes; it runs through the derived constructor chain.
3. **Can an interface have fields?** No instance fields (static members are allowed since C# 8).
4. **Can a class inherit multiple classes?** No. It can implement multiple interfaces.
5. **Can a static class implement an interface?** No.
6. **Can we instantiate a sealed class?** Yes.
7. **Can a struct inherit from a class?** No. It can implement interfaces.
8. **Can we override a non-virtual method?** No. We can only hide it with `new`.
9. **Difference between `override` and `new`?** Override is runtime-resolved; `new` hides based on the reference type.
10. **When does a static constructor run?** Once, before first instance creation or first static member access.
11. **Is `private` constructor useful?** Yes: Singleton, factory methods, static-only classes.
12. **`const` vs `readonly`?** Compile-time vs runtime assignment.
13. **Is `string` a value or reference type?** Reference type, immutable, with value-like equality.
14. **What happens if you unbox to the wrong type?** `InvalidCastException`.
15. **Overloading vs overriding?** Compile-time vs runtime; signature differs vs same.
16. **Why prefer composition?** Lower coupling, more flexibility, runtime swapping.
17. **Abstract class vs interface, short?** Partial implementation and state for related types vs contract for any type.
18. **Can interface members have access modifiers?** Public by default; non-public is possible only with default implementations (C# 8+).
19. **What does `protected internal` mean?** Same assembly OR derived classes.
20. **Why is `Singleton` often considered an anti-pattern?** Global state, hidden dependencies, harder tests. Prefer DI-managed singleton lifetime.
 
---
 
## 14. Common Traps
 
- Saying "value types live on the stack" as a rule.
- Saying "`string +` is always bad".
- Saying "interfaces cannot contain implementation" without mentioning C# 8 defaults.
- Confusing `sealed` method with `sealed` class.
- Confusing **abstraction** (design) with **encapsulation** (data protection).
- Thinking `readonly` makes a referenced object immutable.
- Forgetting that declaring a constructor removes the implicit default one.
- Forgetting the constructor/initializer order in inheritance.
 
---