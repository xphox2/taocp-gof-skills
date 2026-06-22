---
name: design-patterns
description: Use when reviewing or designing code that invokes Gang of Four (GoF) Design Patterns — Singleton, Factory Method, Abstract Factory, Builder, Prototype, Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy, Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor. Triggers on: "design pattern", "GoF", "Gang of Four", "pattern selection", "is this a Singleton", "Observer vs pub/sub", "Strategy vs State", "when to use <pattern>", "anti-pattern", "refactor to pattern". Provides canonical intent, problem, solution, and two lessons (when to apply, when NOT to apply) for all 23 GoF patterns, with cross-cutting anti-patterns checklist and Go/TypeScript/C# language traps. Use ONLY for canonical GoF patterns; for architectural patterns (microservices, event-driven, CQRS, hexagonal) consult separate references.
---

# Design Patterns (Gang of Four)

Source: Gang of Four — *Design Patterns: Elements of Reusable Object-Oriented Software* (Gamma, Helm, Johnson, Vlissides, 1994)
Patterns: 23 canonical patterns in 3 categories
Cross-references: Wikipedia, Refactoring.Guru, SourceMaking

## How to use this skill

This skill provides canonical lessons from the GoF Design Patterns book. When reviewing or designing code, consult the relevant category below before introducing or accepting a pattern. Each pattern entry includes: **Intent** (one sentence), **Problem** (when you reach for it), **Solution** (structure sketch), **Lesson 1 — When to apply**, and **Lesson 2 — When NOT to apply / common misuse**.

Two foundational principles from the book that every lesson below rests on:

- **Program to an interface, not an implementation.** Depend on abstractions so that substituting one object for another doesn't ripple through the codebase.
- **Favor object composition over class inheritance.** Inheritance exposes a subclass to its parent's internals ("white-box reuse"). Composition delegates to held objects ("black-box reuse") and lets you change behavior at runtime by swapping the held object.

The language traps noted in each lesson are tuned for **Go**, **TypeScript**, and **C#** codebases — but the GoF principles are language-agnostic.

---

## Creational Patterns (5)

Creational patterns abstract the instantiation process. They help make a system independent of how its objects are created, composed, and represented.

### 1. Singleton
- **Intent**: Ensure a class has exactly one instance and provide a global point of access to it.
- **Problem**: You need to coordinate access to a shared resource (config, logger, connection pool, process-wide cache) without passing the same handle through every constructor.
- **Solution sketch**: Private constructor; a static field holding the single instance; a static accessor (e.g. `Instance`/`getInstance()`) that lazy-initializes on first call. Thread-safe variants use double-checked locking, `sync.Once`, or eager initialization.
- **Lesson 1 — When to apply**: Singleton fits genuinely process-global resources (app config, telemetry client, hardware handle). In modern Go/TS/C# code, prefer passing that single instance through constructor injection or a DI container — that is testable, mockable, and doesn't hide dependencies. Treat `Singleton` as the exception, not the default.
- **Lesson 2 — When NOT to apply / common misuse**: Singleton breaks testability (you can't substitute a fake without monkey-patching static state) and is a frequent root cause of hidden concurrency bugs (lazy init without proper memory barriers). Go warning: a top-level `var` instance is process-global but lazily initialized without synchronization — fine for stateless helpers, dangerous if the constructor does I/O. C# warning: a `static` field in a class with a public parameterless constructor is *not* a singleton — anyone can `new` it.

### 2. Factory Method
- **Intent**: Define an interface for creating an object, but let subclasses (or implementations) decide which class to instantiate.
- **Problem**: A class can't anticipate the class of objects it must create; subclasses should own the choice.
- **Solution sketch**: A `Creator` declares an abstract factory method returning a `Product` interface. `ConcreteCreator` overrides the method to return a `ConcreteProduct`. The Creator's business logic operates on `Product`, never on the concrete type.
- **Lesson 1 — When to apply**: Factory Method shines at framework extension points (a web framework calls `createRequestHandler()` that user code overrides) and at library/plugin boundaries where you want consumers to supply implementations without modifying the library. In Go, prefer returning an interface from a constructor function (`NewTransport() Transport`) over an abstract base class — same shape, idiomatic to the language.
- **Lesson 2 — When NOT to apply / common misuse**: Reaching for Factory Method "just in case" produces empty subclass ceremony. If the product type is fixed and unlikely to grow, a plain constructor is clearer. Also avoid the *parameterized factory* anti-pattern — a factory method with a switch over a type argument usually wants to be replaced by polymorphism on the type itself.

### 3. Abstract Factory
- **Intent**: Provide an interface for creating *families* of related or dependent objects without specifying their concrete classes.
- **Problem**: You need to assemble a set of objects that must work together (UI controls matching an OS theme, persistence stack matching a database) and you want to swap the whole family in one place.
- **Solution sketch**: A factory interface with one method per product in the family (e.g. `createButton()`, `createCheckbox()`). Concrete factories (`WinFactory`, `MacFactory`) return a coherent set of concrete products that interoperate. Client code depends only on the abstract factory + abstract products.
- **Lesson 1 — When to apply**: Use when cross-product consistency matters — a Modern button must not be paired with a Victorian checkbox. In cross-platform UI work, driver abstractions, or themed rendering, Abstract Factory gives you a single switch point that changes every product consistently. The cost (many interfaces) only pays off when the family is genuinely non-trivial.
- **Lesson 2 — When NOT to apply / common misuse**: Abstract Factory is heavyweight — one interface per product, plus N concrete factories. If you have only one product family, or products can mix freely, use a plain Factory Method or composition instead. A common misuse is forcing unrelated types into the same family just to share a factory switch.

### 4. Builder
- **Intent**: Separate the construction of a complex object from its representation so the same construction process can create different representations.
- **Problem**: A constructor with many optional parameters (the "telescoping constructor" anti-pattern) becomes unreadable and error-prone when most combinations are unused.
- **Solution sketch**: A `Builder` exposes fluent setters (`.setSeats(...).setGPS(...)`) returning `this`. A final `build()` method validates and produces the immutable product. An optional `Director` can encapsulate canonical build sequences.
- **Lesson 1 — When to apply**: Builder is right when an object has four or more optional fields, when many fields are mutually dependent (requiring cross-field validation), or when construction has step ordering. In TypeScript, fluent builders are natural; in C#, the same pattern appears as `XBuilder.Build()`. In Go, builders are less common — Go favors functional options (`New(opts ...Option)`) for the same problem with less ceremony.
- **Lesson 2 — When NOT to apply / common misuse**: Don't introduce a Builder for a type with one or two fields — that's just a constructor in disguise. Don't make the builder mutable after `build()` without resetting — that leads to "why does my config keep changing?" bugs. Avoid builders that require all fields to be set (use the constructor) or that allow partially-built objects to leak out before `build()`.

### 5. Prototype
- **Intent**: Create new objects by cloning an existing one, rather than by instantiating from a class.
- **Problem**: You want to create a copy without coupling to the concrete class — common when the class is loaded at runtime, registered externally, or when creating a fresh instance is more expensive than copying.
- **Solution sketch**: A prototype interface declares `clone()`. Concrete prototypes implement cloning by copying their own fields (often via a copy constructor `new ConcretePrototype(this)`). An optional registry maps keys to pre-built prototype instances.
- **Lesson 1 — When to apply**: Use when instantiating is more expensive than copying (deep graphs, pre-validated configs, objects that came from another subsystem you don't control). In TypeScript/C#, `Object.MemberwiseClone`/`this.clone()` or `structuredClone` covers the common case. In Go, `gob.Encode/Decode` or manual field-by-field copy is the idiomatic shape.
- **Lesson 2 — When NOT to apply / common misuse**: Prototype's failure mode is **shallow vs deep copy**. Cloning an object graph that contains shared references (DB connections, file handles, observer lists) silently aliases them — both clones mutate the shared state. Watch for this especially with reference-type fields in C#/TS and pointer/slice fields in Go. If your object has a non-trivial graph, prototype is risky; Builder or Factory is usually safer.

---

## Structural Patterns (7)

Structural patterns compose classes and objects into larger structures while keeping them flexible and efficient.

### 6. Adapter
- **Intent**: Convert the interface of a class into another interface clients expect; let otherwise-incompatible classes work together.
- **Problem**: You want to integrate a third-party library, legacy class, or new component whose API doesn't match what the rest of your code expects.
- **Solution sketch**: An `Adapter` implements the client's expected interface and wraps the incompatible `Adaptee`, translating each call. Object adapters hold a reference to the adaptee; class adapters use multiple inheritance (rare in Go/TS/C#).
- **Lesson 1 — When to apply**: Adapter is the right tool at every boundary between code you control and code you don't (SDKs, external APIs, legacy modules). In real codebases, *every* non-trivial client of an external service ends up needing an adapter — that's normal. In Go, this often appears as a thin struct that satisfies an interface the consumer expects; in TypeScript, a wrapper module re-exports a remapped surface.
- **Lesson 2 — When NOT to apply / common misuse**: Don't use Adapter to paper over a leaky abstraction you control — fix the underlying interface. Also avoid "adapting everything" — every wrapper layer makes stack traces longer and indirection harder to follow. One adapter per external dependency, no more.

### 7. Bridge
- **Intent**: Decouple an abstraction from its implementation so the two can vary independently.
- **Problem**: You have a class hierarchy that explodes combinatorially when you try to extend it along two (or more) independent dimensions (e.g. shape × color, abstraction × platform).
- **Solution sketch**: Split the two dimensions into separate class hierarchies. The abstraction holds a pointer/reference to an implementor interface. Subclasses of the abstraction refine behavior; concrete implementors carry the platform-specific code.
- **Lesson 1 — When to apply**: Use when you face an N×M class explosion (every new dimension multiplies subclasses), or when you know abstractions and implementations will evolve independently. In C#, Bridge shows up as dependency injection of an `IRenderer` into an `IWindow`; in Go, it's a struct embedding an interface field. Bridge is essentially "composition to defeat inheritance."
- **Lesson 2 — When NOT to apply / common misuse**: Bridge is overkill for a single dimension or for stable relationships. Don't use it preemptively for "we might add a new platform someday" — YAGNI applies; refactor to Bridge when the second axis actually appears. Also distinguish Bridge from Adapter: Bridge is designed up front (both sides known), Adapter is retrofitted (one side is fixed legacy).

### 8. Composite
- **Intent**: Compose objects into tree structures and let clients treat individual objects (leaves) and compositions of objects (containers) uniformly.
- **Problem**: Your domain is hierarchical (org chart, file system, UI widget tree, AST, BOM) and you want to apply the same operation to a single item or a whole subtree without type-checking.
- **Solution sketch**: A `Component` interface declares operations shared by leaves and containers. `Leaf` implements them directly. `Composite` implements them by delegating to each child and combining results (typically sum/collect/concat).
- **Lesson 1 — When to apply**: Composite is right when the recursive "whole-part" structure *is* your domain — UI scene graphs, org structures, document outlines, JSON-shaped configs. In TypeScript and C#, generic composites (`Composite<T>`) are common; in Go, interfaces + recursion in struct methods give the same shape without generics gymnastics.
- **Lesson 2 — When NOT to apply / common misuse**: Composite tempts you to leak container concerns (Add/Remove) into the Component interface "for uniformity" — that violates ISP and forces leaves to implement no-op adders. Prefer a separate container-only subinterface. Also: avoid Composite when children have very different operations from leaves — the uniform interface will be either empty or dishonest.

### 9. Decorator
- **Intent**: Attach additional responsibilities to an object dynamically without affecting other objects of the same class.
- **Problem**: You want to add behavior to individual objects (not whole classes), and subclassing is impractical — either because the class is sealed, or because you'd need a combinatorial explosion of subclasses.
- **Solution sketch**: A `Decorator` implements the same interface as the `Component` it wraps. Each method delegates to the wrapped object and adds behavior before/after the delegation. Multiple decorators can be stacked.
- **Lesson 1 — When to apply**: Decorator is the cleanest way to add cross-cutting concerns (logging, caching, retry, auth checks, compression) at runtime without modifying the wrapped code. In modern .NET, middleware is Decorator on `HttpClient`/`Stream`. In Go, it's `io.Reader` wrapping `io.Reader`. In TypeScript, it's higher-order functions around a service. The pattern maps directly to Open/Closed Principle.
- **Lesson 2 — When NOT to apply / common misuse**: Decorator order can matter — `(Compression ∘ Encryption)` is not the same as `(Encryption ∘ Compression)`. Stack too many decorators and debugging becomes hell ("which layer threw?"). Also, don't use Decorator when the variation is *static* — a class with a feature flag is clearer. And don't make decorators depend on concrete classes; they must implement the same interface to be interchangeable.

### 10. Facade
- **Intent**: Provide a unified, high-level interface to a set of interfaces in a subsystem, making the subsystem easier to use.
- **Problem**: A subsystem has many classes and intricate call sequences; most clients only need a small slice of its functionality and shouldn't have to learn the whole API.
- **Solution sketch**: A `Facade` class exposes a few coarse-grained methods that internally orchestrate the subsystem objects. The subsystem remains fully accessible for power users; the facade is just the convenient front door.
- **Lesson 1 — When to apply**: Facade is right at every integration boundary — wrapping a third-party SDK, exposing a clean API over your own internal modules, or providing a stable contract over a refactor-prone internals. In microservices, the API gateway is a Facade. The facade does *not* prevent direct subsystem access; it just makes the common case trivial.
- **Lesson 2 — When NOT to apply / common misuse**: Facade can drift into **God Object** — a single class that knows everything and orchestrates everything. If your facade is hundreds of lines and depends on every module in the codebase, split it into a few targeted facades or per-feature service classes. Also: a facade that adds *new* behavior (rather than just re-routing calls) is no longer a facade — it's a Mediator or a Controller.

### 11. Flyweight
- **Intent**: Use sharing to support large numbers of fine-grained objects efficiently by storing common (intrinsic) state externally and passing per-instance (extrinsic) state in.
- **Problem**: You need to create an enormous number of similar objects and they consume more memory than your budget allows (typical cases: characters in a text editor, particles in a game, nodes in a rendering tree).
- **Solution sketch**: Split object state into intrinsic (shared, stored once in a `Flyweight`) and extrinsic (passed in by the caller). Use a factory/cache to ensure one flyweight per distinct intrinsic value. Clients hold lightweight context objects that reference the shared flyweight.
- **Lesson 1 — When to apply**: Reach for Flyweight only after profiling confirms a memory problem caused by many small objects with redundant data. In Go, this pattern appears as `sync.Pool` for buffer reuse; in C#, `string.Intern` is a built-in flyweight. Don't apply preemptively — the added indirection and immutability requirement have a real cost.
- **Lesson 2 — When NOT to apply / common misuse**: Flyweight **requires immutability** of the shared object — any mutation corrupts every context that references it. That's the single biggest source of bugs. Also don't use it for "we have 100 objects" — that's not a memory problem; that's just data. The classic 10,000+ threshold is a useful heuristic.

### 12. Proxy
- **Intent**: Provide a surrogate or placeholder for another object to control access to it.
- **Problem**: You need to add a layer of indirection in front of a real object for one of several reasons: lazy initialization, access control, caching, logging, remote access, or reference counting.
- **Solution sketch**: A `Proxy` implements the same interface as the `RealSubject`. It holds a reference (creating the real subject lazily if needed) and intercepts calls — sometimes adding pre/post behavior, sometimes returning a cached/derived result.
- **Lesson 1 — When to apply**: Proxy is everywhere in modern code, often invisibly. ORM lazy-loading, AOP advice, `IDispatch`/`IDispatcher`, Java/C# dynamic proxies, gRPC clients, Go's `httptest.NewRecorder` — all proxies. Use Proxy when the real object is expensive to create, remote, needs guarding, or needs observation. The GoF concern is generic; the modern variations (virtual, protection, remote, caching, smart reference) cover most real cases.
- **Lesson 2 — When NOT to apply / common misuse**: Don't use Proxy when the underlying object is cheap and already in-process — the indirection adds overhead with no benefit. Don't use Proxy to hide a circular dependency — fix the dependency. And don't let a Proxy transparently add behavior the client doesn't know about (e.g. a "caching proxy" that returns slightly stale data without a TTL or invalidation) — the contract must remain honest.

---

## Behavioral Patterns (11)

Behavioral patterns are concerned with algorithms and the assignment of responsibilities between objects. They describe not just patterns of objects or classes but also the patterns of communication between them.

### 13. Chain of Responsibility
- **Intent**: Pass a request along a chain of handlers; each handler decides either to process it or to forward it to the next handler.
- **Problem**: A request must be processed by one of several handlers, but the handler isn't known in advance (or should be configurable), and you want to decouple sender from receiver.
- **Solution sketch**: A `Handler` interface defines a method (often `setNext` + `handle(request)`). Concrete handlers either process the request or pass it to the next handler in the chain. The client assembles the chain (composition root / DI).
- **Lesson 1 — When to apply**: Use when multiple potential handlers could process a request, when the handler set must be configurable at runtime (auth middleware stacks, validation pipelines, ASP.NET `IExceptionFilter`s, Express middleware), or when the order of handlers matters. In C#, middleware pipelines are textbook Chain of Responsibility. In Go, `http.Handler` chains are the same idea. The key win: sender doesn't know who's handling.
- **Lesson 2 — When NOT to apply / common misuse**: Two real traps. (1) **Untracked failures**: a request falls off the end of the chain and the client gets a silent no-op. Always validate chain construction or return an "unhandled" signal. (2) **Order sensitivity without documentation**: when handler order matters (e.g. auth before logging), make it explicit. Also avoid CoR for branching logic — if you only have a switch on a type, polymorphism is simpler than a chain.

### 14. Command
- **Intent**: Encapsulate a request as an object, thereby letting you parameterize clients with different requests, queue or log requests, and support undo.
- **Problem**: You want to decouple the object issuing a request (button, menu, job queue) from the object that knows how to execute it. You also want undo/redo, queuing, or audit logging for free.
- **Solution sketch**: A `Command` interface declares `execute()` (and usually `undo()` / `canUndo()`). Each concrete command stores the receiver and parameters. An `Invoker` (button, queue, scheduler) holds a command and calls it. Optionally, a history stack supports undo.
- **Lesson 1 — When to apply**: Command is the right shape for any "thing you can do later or undo" — CQRS command handlers, Redux actions, transaction scripts, job queues, undo/redo stacks, GUI button bindings. In C#, `ICommand`/`RelayCommand` is the canonical implementation. In Go, a `func()` or a struct with an `Execute` method captures the same idea. The pattern's superpower is making actions first-class values.
- **Lesson 2 — When NOT to apply / common misuse**: Don't use Command for trivial method calls — wrapping `SaveFile()` in a `SaveFileCommand` for no benefit is bureaucracy. Avoid commands that leak too much state — they become god-objects. And when undo is "expensive state snapshots" rather than "compute inverse," consider Memento alongside, or replace with event sourcing.

### 15. Interpreter
- **Intent**: Given a language, define a representation for its grammar along with an interpreter that uses the representation to interpret sentences in the language.
- **Problem**: A class of problems recurs in a well-understood domain and can be expressed as a simple language — e.g. search filters, rule expressions, math formulas, configuration DSLs.
- **Solution sketch**: Each grammar rule maps to a class. Terminal rules are leaves; non-terminals reference other rules via the Composite pattern. An `interpret(Context)` method traverses the AST, mutating the context's state.
- **Lesson 1 — When to apply**: Use only when the grammar is small and stable — regex-like DSLs, boolean filters, simple math expressions, permission expressions. The Composite-based AST is the cleanest representation, and Visitor pairs well with it for adding new operations.
- **Lesson 2 — When NOT to apply / common misuse**: Interpreter is **the most over-applied GoF pattern**. If your grammar has more than a dozen rules, ambiguous constructs, or performance requirements, use a real parser generator (ANTLR, PEG, parser combinators) instead — the GoF "class per rule" approach scales poorly. Modern rule engines, LINQ expressions, or expression trees are usually better choices for the kinds of "little languages" the pattern targets.

### 16. Iterator
- **Intent**: Provide a way to access elements of an aggregate object sequentially without exposing its underlying representation.
- **Problem**: A collection can be a list, tree, graph, or custom structure; clients want to traverse it without knowing the internals, possibly in multiple ways simultaneously.
- **Solution sketch**: An `Iterator` interface declares `next()`, `hasNext()` (and optionally `current()` / `reset()`). Concrete iterators encapsulate traversal state — including position in a tree, filter state, lazy fetching, etc. The collection exposes one or more factory methods for iterators.
- **Lesson 1 — When to apply**: In modern languages, iterators are usually built-in (`for...of`, `foreach`, `range`, Rust iterators, Go `range`). The pattern still matters when: (1) you have a custom collection (tree, graph, lazy stream) that needs multiple traversal modes; (2) you want concurrent iteration over the same collection without interference; (3) you want to expose iteration without leaking the underlying type. In Go, `func(yield func() bool)` and the iterator package are the modern idiomatic form.
- **Lesson 2 — When NOT to apply / common misuse**: Don't reinvent iteration over a plain array or slice. Don't expose mutable iterators that allow re-entrant modification of the underlying collection mid-traversal — that's a classic source of `ConcurrentModificationException` / `IndexOutOfRange` bugs. And avoid iterators that do work in their constructor — they should lazy-initialize on first `next()`.

### 17. Mediator
- **Intent**: Define an object that encapsulates how a set of objects interact, promoting loose coupling by keeping objects from referring to each other explicitly.
- **Problem**: A set of objects communicate in a tangled web of direct references; changes to one ripple to many others, and the individual components become unreusable outside their specific group.
- **Solution sketch**: A `Mediator` interface declares the communication protocol (often a single `notify(sender, event)`). Components hold a reference to the mediator and call it instead of each other. The concrete mediator contains all the coordination logic.
- **Lesson 1 — When to apply**: Use when a set of related components (UI dialog, workflow, chat room, game entities) need to coordinate but should remain individually testable and reusable. A classic example: a dialog form where checkboxes enable/disable fields, the submit button validates, and the error label updates — all routed through the dialog as mediator. In C#, MediatR (the library) brings the pattern to in-process messaging.
- **Lesson 2 — When NOT to apply / common misuse**: Mediator becomes a **God Object** if every interaction is centralized in it. If your mediator has thousands of lines of `if/else` on event types, it's really a controller / orchestrator pretending to be a pattern. Split by bounded context. Also: don't use Mediator for two-object communication — direct calls are simpler and clearer.

### 18. Memento
- **Intent**: Capture and externalize an object's internal state without violating encapsulation, so the object can be restored to this state later.
- **Problem**: You need undo/redo, transactional rollback, or snapshots — but the object's state is private and exposing it via getters/setters would break encapsulation.
- **Solution sketch**: The `Originator` (the object whose state changes) creates a `Memento` value object containing its state snapshot. A `Caretaker` (history stack, command queue) holds mementos but cannot read their contents. The originator restores from its own memento.
- **Lesson 1 — When to apply**: Memento is the cleanest undo implementation when the originator is the only one that needs to interpret the snapshot. Command + Memento together (Command stores the Memento before executing) is the canonical pattern for text-editor undo. In TypeScript, `structuredClone(state)` plus a history stack is the idiomatic 2024+ implementation.
- **Lesson 2 — When NOT to apply / common misuse**: Mementos that hold large state graphs (entire documents, big graphs) consume significant memory — a 100-step undo stack can blow up RAM. Either limit history depth, snapshot only deltas, or fall back to event sourcing. Also, in dynamic languages without true immutability, you can't fully enforce that the caretaker doesn't mutate the snapshot — design around this.

### 19. Observer
- **Intent**: Define a one-to-many dependency between objects so that when one object changes state, all its dependents are notified automatically.
- **Problem**: You have a subject whose state changes affect a variable, unknown-until-runtime set of dependents — and you don't want the subject to know them by type.
- **Solution sketch**: The `Subject` (publisher) maintains a list of `Observer` references. On state change it iterates and calls `update()` on each. Observers register/unregister at runtime. All observers implement a common interface so the subject doesn't couple to concrete classes.
- **Lesson 1 — When to apply**: Observer is everywhere — DOM events, RxJS Observables, C# `event`/`IObservable`, Go channels (loosely), `addEventListener`, message buses, pub/sub systems. Use it for *one-to-many state propagation* where the publisher doesn't know who cares. The decoupling is the win: adding a new subscriber doesn't touch the publisher.
- **Lesson 2 — When NOT to apply / common misuse**: Two big traps. (1) **Observer chains become control flow**: if observers trigger more observers, you've built an event-driven spaghetti that no one can debug. Use it only for true fan-out notification, not for orchestration. (2) **Lifecycle leaks**: in long-lived publishers, observers that fail to unsubscribe cause memory leaks. In C# `event`s, prefer weak event patterns; in JS, always pair `addEventListener` with `removeEventListener`. Also: never let an observer's exception kill the others — wrap each `update()` call in try/catch.

### 20. State
- **Intent**: Let an object alter its behavior when its internal state changes; the object will appear to change its class.
- **Problem**: An object's behavior depends on a state field, and the conditional logic over that state has grown into a sprawling switch/if chain that bloats every method and resists change.
- **Solution sketch**: A `Context` holds a reference to a `State` interface. Each `ConcreteState` implements the operations appropriate to that state and can request a transition by setting a new state on the context. The context delegates every state-dependent call to its current state object.
- **Lesson 1 — When to apply**: Use when you have a clear finite state machine — `Draft → Moderation → Published`, `New → Processing → Shipped → Delivered`, TCP connection states, media player states, document workflow. The pattern wins big when transitions are explicit and the number of states grows. Order processing, parsers, network protocols, and game AI are canonical domains.
- **Lesson 2 — When NOT to apply / common misuse**: Don't use State for two or three simple states — an enum + switch is clearer. Don't use it when transitions are external (driven by user input alone, with no internal logic) — that's just a controller. And avoid States that know too much about each other — if every state constructor calls `new OtherState(...)`, the abstraction is leaking. A common Shape/UML tools trope where every state knows the entire FSM is a code smell.

### 21. Strategy
- **Intent**: Define a family of algorithms, encapsulate each one, and make them interchangeable; the algorithm varies independently from the clients that use them.
- **Problem**: You have a class whose behavior should be selectable from a family of algorithms, and you want to avoid a forest of conditional branches.
- **Solution sketch**: A `Strategy` interface declares the algorithm method. Each `ConcreteStrategy` implements one variant. The `Context` holds a strategy reference and delegates the work to it. The client picks the strategy at construction or runtime.
- **Lesson 1 — When to apply**: Use when you have multiple legitimate ways to do the same thing (sorting algorithms, compression codecs, pricing rules, validators, serializers, retry policies) and you want to swap them without modifying the consumer. Strategy is the cleanest expression of Open/Closed Principle. In C#, `IComparer<T>`, `IEqualityComparer<T>`, and `IFormatter` are all strategy interfaces. In Go, function values are an excellent strategy substitute when the algorithm has no state.
- **Lesson 2 — When NOT to apply / common misuse**: Don't introduce a Strategy interface with one implementation — that's a needless abstraction. Also, a strategy that needs to read private fields of the context is a sign the algorithm belongs *inside* the context, not outside. Finally, distinguish from State: Strategy is chosen by the client, State transitions autonomously; mixing the two ("strategies that decide which strategy comes next") is a code smell.

### 22. Template Method
- **Intent**: Define the skeleton of an algorithm in a superclass, letting subclasses override specific steps without changing the algorithm's structure.
- **Problem**: Several classes contain nearly identical algorithms with minor differences in specific steps, and you want to eliminate the duplication without sacrificing the variation points.
- **Solution sketch**: An abstract `BaseClass` implements a `templateMethod()` that calls a series of `step()` methods. Subclasses override the steps but not the template. Optional steps are *hooks* with empty default implementations.
- **Lesson 1 — When to apply**: Use when you have a stable algorithm structure with variant steps — test framework lifecycles (`SetUp → RunTest → TearDown`), build pipelines (parse → validate → emit), HTTP request handling (parse → authenticate → route → respond), data-mining formats (open → extract → parse → analyze → report). The pattern preserves the invariant structure while letting subclasses vary specific points.
- **Lesson 2 — When NOT to apply / common misuse**: Template Method is inheritance-based, so it carries the usual inheritance tax (white-box reuse, fragile base class). Modern alternatives often read better: (1) composition + function callbacks (Go's `func` fields, C# delegates, TS function props), (2) Strategy when the variation is at a single step, (3) hooks when there's only one variant point. Also: don't make template methods depend on lots of subclass-implemented steps — the more override points, the harder the resulting class is to understand. And avoid the *Liskov violation*: suppressing a default step implementation in a subclass (e.g. a subclass that breaks the invariant by no-op-ing a "must call this" hook).

### 23. Visitor
- **Intent**: Represent an operation to be performed on elements of an object structure; Visitor lets you define a new operation without changing the classes of the elements.
- **Problem**: You need to perform many distinct operations on a stable object structure (an AST, a document model, a composite tree), and adding each operation as a method on the elements pollutes their interface and breaks Open/Closed.
- **Solution sketch**: A `Visitor` interface declares a `visit` method per concrete element type (this is *double dispatch*: the element knows its type and calls the right `visitX` on the visitor). Each `ConcreteElement.accept(visitor)` calls back to the visitor's type-specific method. New operations = new Visitor; new element types = changes everywhere.
- **Lesson 1 — When to apply**: Use when you have a stable element hierarchy with frequent new operations — compilers/interpreters (type checking, optimization, codegen as separate visitors on the AST), document/object serializers (JSON, XML, Protobuf), tree reducers. The asymmetry is the key: operations grow, element types rarely do.
- **Lesson 2 — When NOT to apply / common misuse**: Visitor's Achilles' heel is **adding a new element type** — every visitor must be updated. In Go and TypeScript, pattern matching (or its near-equivalent) often replaces Visitor with less ceremony. Don't use Visitor when the element hierarchy itself is changing often; do use it when operations are proliferating. Also: Visitor requires elements to expose `accept(visitor)`, which means modifying every element class — that's a real cost on a stable codebase and a blocker on a sealed one.

---

## Quick reference: when the same idea appears under different names

Many of these patterns are structurally similar (composition + delegation). The GoF authors themselves pointed out that Bridge, State, Strategy, and Adapter share a common shape; the difference is *intent*, not structure. When reviewing code:

- **Adapter** translates an existing interface you don't control.
- **Decorator** enhances behavior without changing the interface.
- **Facade** simplifies a whole subsystem behind one entry point.
- **Proxy** controls access while preserving the interface.
- **Strategy** lets a client pick the algorithm at runtime.
- **State** transitions between algorithms autonomously based on internal state.
- **Mediator** centralizes coordination between many peers.
- **Observer** broadcasts state changes to interested subscribers.

If you find yourself asking "is this Decorator or Proxy?" — the answer is usually given by *intent*, not by who-calls-whom. Look at the noun in the comments: "wrap to add behavior" = Decorator; "stand in for a remote/expensive/protected object" = Proxy.

## Cross-cutting anti-patterns to flag in code review

These show up repeatedly across the 23 patterns:

1. **God Object from Mediator/Facade** — one class that knows every other class. Split by bounded context.
2. **Pattern-by-rote** — applying patterns because a book said so, not because the problem demands them. A switch statement is not a State-machine catastrophe.
3. **Observer-mediated control flow** — events that trigger events that trigger events, with no one able to trace the path. Use a mediator/command for orchestration; reserve Observer for fan-out notification.
4. **Inheritance as a substitute for composition** — especially in Template Method, State, and Strategy hierarchies that could be 50 lines of code as plain functions/closures.
5. **Singleton as default scope** — global state by another name; prefer DI for testability. The GoF authors themselves would have removed Singleton had they rewritten the book (Gamma, 2009).
6. **Premature Factory/Abstract Factory** — building pluggable object hierarchies before the second concrete type exists. YAGNI applies; refactor when the second axis appears.
