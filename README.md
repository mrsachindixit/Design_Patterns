# Design Patterns

*By Sachin Dixit*

## OOPs

- Object
  - Traditional view: object = data with methods
  - New view: object = entity that has responsibilities. Responsibilities define the behavior of the object
- Polymorphism, Encapsulation, Abstraction: which is more important?
- Encapsulation
  - Traditional view: Encapsulation = data hiding
  - New view: Encapsulation = any kind of hiding
- Object Modelling (and UML)
- OOAD: Assigning responsibilities to objects!
- Single responsibility principle
- Open for extension, closed for modification
- Liskov: derived class must be substitutable for their base class
- Dependency inversion
- Interface segregation (specialization)

## What: Design Patterns

- Reuse solutions – can learn from the experts
- Establish common terminology – design patterns provide a common point of reference during analysis and design
- Big picture strategies for creating good object-oriented designs (Gang of Four)
  - Design to interfaces
  - Favor aggregation (composition) over inheritance (generalization)
  - Find what varies and encapsulate it

## Design Patterns: Why?

- Finding appropriate objects
- Determining object granularity
- Specifying object interfaces
  - APIs
  - Tightly coupled code
  - Future proofing
  - Code clarity
- Specifying object implementations
  - Object relations are dynamic – class relations are static
- Object relations
  - Association
  - Aggregation
  - Composition-containment

## Elements of Design Patterns

Design patterns have 4 essential elements:

- **Pattern name:** increases vocabulary of designers
- **Problem:** intent, context, when to apply
- **Solution:** UML-like structure, abstract code
- **Consequences:** results and tradeoffs

GoF as well as extended list. We will use the following repos for our study:

- https://github.com/iluwatar/java-design-patterns
- Fall back repo: https://github.com/RefactoringGuru/design-patterns-java

## Creational

- **Abstract Factory** — Creates an instance of several families of classes
- **Builder** — Separates object construction from its representation
- **Factory Method** — Creates an instance of several derived classes
- **Object Pool** — Avoid expensive acquisition and release of resources by recycling objects that are no longer in use
- **Prototype** — A fully initialized instance to be copied or cloned
- **Singleton** — A class of which only a single instance can exist

## Structural

- **Adapter** — Match interfaces of different classes
- **Bridge** — Separates an object's interface from its implementation
- **Composite** — A tree structure of simple and composite objects
- **Decorator** — Add responsibilities to objects dynamically
- **Facade** — A single class that represents an entire subsystem
- **Flyweight** — A fine-grained instance used for efficient sharing
- **Private Class Data** — Restricts accessor/mutator access
- **Proxy** — An object representing another object

## Behavioral

- **Chain of Responsibility** — A way of passing a request between a chain of objects
- **Command** — Encapsulate a command request as an object
- **Interpreter** — A way to include language elements in a program
- **Iterator** — Sequentially access the elements of a collection
- **Mediator** — Defines simplified communication between classes
- **Memento** — Capture and restore an object's internal state
- **Null Object** — Designed to act as a default value of an object
- **Observer** — A way of notifying change to a number of classes
- **State** — Alter an object's behavior when its state changes
- **Strategy** — Encapsulates an algorithm inside a class
- **Template Method** — Defer the exact steps of an algorithm to a subclass
- **Visitor** — Defines a new operation to a class without change

## Factory

- **Problem:** A framework needs to standardize the architectural model for a range of applications, but allow for individual applications to define their own domain objects and provide for their instantiation.
- **Solution:** Define an interface for creating an object, but let subclasses decide which class to instantiate. Factory Method lets a class defer instantiation to subclasses. Defining a "virtual" constructor. The `new` operator considered harmful.
- Technically not a GoF pattern — a variation of the GoF **Abstract Factory** pattern

## Abstract Factory

- **Problem:** How to deal with a situation where families of objects might be used
- **Solution:** Create instances of classes belonging to different families.
- Factory method is often used in the abstract factory pattern to implement the create methods.

## Builder

- **Problem:** An application needs to create the elements of a complex aggregate. The specification for the aggregate exists on secondary storage and one of many representations needs to be built in primary storage.
- **Solution:** Separate the construction of a complex object from its representation so that the same construction process can create different representations. Parse a complex representation, create one of several targets.

## Prototype

- **Problem:** Application "hard wires" the class of object to create in each "new" expression.
- **Solution:** Specify the kinds of objects to create using a prototypical instance, and create new objects by copying this prototype. Co-opt one instance of a class for use as a breeder of all future instances. The `new` operator considered harmful.

## Singleton

- **Problem:** Exactly one instance of a class is allowed. Objects need a global and single point of access.
- **Solution:** Define a static method of the class that returns the singleton: `getInstance()`
- Thread-safe implementation for multi-threading use
- Lazy instantiation / Early instantiation

## Object Pool

- Caching the instances that are costly to create every time. Also called Object Cache or Resource Cache design pattern. It is advised to keep all reusable expensive objects that are not currently in use in the container so that they can be managed by one rational policy. To achieve this, the reusable Pool class is designed to be a singleton class.

## Adapter Pattern

- **Problem:** How to resolve incompatible interfaces, or how to provide a stable interface to similar components with different interfaces.
- **Solution:** Convert the original interface of a component into another interface, through an intermediate adapter object.
- Note: the **Adapter** pattern is an application of **Polymorphism**

## Bridge Pattern

- **Problem:** How to resolve incompatible interfaces, or how to provide a stable interface to similar components with different interfaces.
- **Solution:** Decouple an abstraction from its implementation so that the two can vary independently. Publish interface in an inheritance hierarchy, and bury implementation in its own inheritance hierarchy. Beyond encapsulation, to insulation.

## Composite Pattern

- **Problem:** How to treat a group or composition structure of objects the same way (polymorphically) as a non-composite (atomic) object?
- **Solution:** Define classes for composite and atomic objects so that they implement the same interface.

## Decorator Pattern

- **Problem:** You want to add behavior or state to individual objects at run-time. Inheritance is not feasible because it is static and applies to an entire class.
- **Solution:** Attach additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality. Client-specified embellishment of a core object by recursively wrapping it.

## Facade Pattern

- **Problem:** A segment of the client community needs a simplified interface to the overall functionality of a complex subsystem.
- **Solution:** Define a single point of contact to the subsystem – a façade that wraps the subsystem. This façade object presents a single unified interface and is responsible for collaborating with the subsystem components.

## Flyweight Pattern

- **Problem:** Designing objects down to the lowest levels of system "granularity" provides optimal flexibility, but can be unacceptably expensive in terms of performance and memory usage.
- **Solution:** Use sharing to support large numbers of fine-grained objects efficiently.

## Proxy Pattern

- **Problem:** You need to support resource-hungry objects, and you do not want to instantiate such objects unless and until they are actually requested by the client.
- **Solution:** Provides a class which limits the access to the original class. It might be for security reasons, to reduce memory footprint, or to avoid complex object usage.

## Chain of Responsibility Pattern

- **Problem:** There is a potentially variable number of "handler" or "processing element" or "node" objects, and a stream of requests that must be handled. Need to efficiently process the requests without hard-wiring handler relationships and precedence, or request-to-handler mappings.
- **Solution:** Avoid coupling the sender of a request to its receiver by giving more than one object a chance to handle the request. Chain the receiving objects and pass the request along the chain until an object handles it. Launch-and-leave requests with a single processing pipeline that contains many possible handlers. An object-oriented linked list with recursive traversal.

## Command Pattern

- **Problem:** Encapsulate a request as an object, thereby letting you parametrize clients with different requests, queue or log requests, and support undoable operations. Promote "invocation of a method on an object" to full object status. An object-oriented callback.
- **Solution:** Need to issue requests to objects without knowing anything about the operation being requested or the receiver of the request.

## Interpreter Pattern

- **Problem:** A class of problems occurs repeatedly in a well-defined and well-understood domain. If the domain were characterized with a "language", then problems could be easily solved with an interpretation "engine".
- **Solution:** Given a language, define a representation for its grammar along with an interpreter that uses the representation to interpret sentences in the language. Map a domain to a language, the language to a grammar, and the grammar to a hierarchical object-oriented design.

## Iterator Pattern

- **Problem:** Need to "abstract" the traversal of wildly different data structures so that algorithms can be defined that are capable of interfacing with each transparently.
- **Solution:** Provide a way to access the elements of an aggregate object sequentially without exposing its underlying representation.

## Mediator Pattern

- **Problem:** We want to design reusable components, but dependencies between the potentially reusable pieces demonstrates the "spaghetti code" phenomenon (trying to scoop a single serving results in an "all or nothing clump").
- **Solution:** Define an object that encapsulates how a set of objects interact. Mediator promotes loose coupling by keeping objects from referring to each other explicitly, and it lets you vary their interaction independently. Design an intermediary to decouple many peers. Promote the many-to-many relationships between interacting peers to "full object status".

## Memento Pattern

- **Problem:** Need to restore an object back to its previous state (e.g. "undo" or "rollback" operations).
- **Solution:** Without violating encapsulation, capture and externalize an object's internal state so that the object can be returned to this state later. A magic cookie that encapsulates a "check point" capability. Promote undo or rollback to full object status.

## Observer Pattern

- **Problem:** A large monolithic design does not scale well as new graphing or monitoring requirements are levied.
- **Solution:** Define a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically. Encapsulate the core (or common or engine) components in a Subject abstraction, and the variable (or optional or user interface) components in an Observer hierarchy. Pub-sub pattern.

## State Pattern

- **Problem:** A monolithic object's behavior is a function of its state, and it must change its behavior at run-time depending on that state. Or, an application is characterized by large and numerous case statements that vector flow of control based on the state of the application.
- **Solution:** Allow an object to alter its behavior when its internal state changes. The object will appear to change its class. An object-oriented state machine.

## Strategy Pattern

- **Problem:** How to design for varying but related algorithms or policies? How to design for the ability to change these algorithms or policies?
- **Solution:** Define each algorithm/strategy in a separate class with a common interface.

## Template Method Pattern

- **Problem:** Define the skeleton of an algorithm in an operation, deferring some steps to client subclasses. Template Method lets subclasses redefine certain steps of an algorithm without changing the algorithm's structure. Base class declares algorithm 'placeholders', and derived classes implement the placeholders.
- **Solution:** Two different components have significant similarities, but demonstrate no reuse of common interface or implementation. If a change common to both components becomes necessary, duplicate effort must be expended.

## Visitor Method Pattern

- **Problem:** Many distinct and unrelated operations need to be performed on node objects in a heterogeneous aggregate structure. You want to avoid "polluting" the node classes with these operations. And, you don't want to have to query the type of each node and cast the pointer to the correct type before performing the desired operation.
- **Solution:** Represent an operation to be performed on the elements of an object structure. Visitor lets you define a new operation without changing the classes of the elements on which it operates. The classic technique for recovering lost type information. Do the right thing based on the type of two objects. Double dispatch.

## Cautions

- Design patterns are good guidance, not an end in design
- Design patterns are defined for each domain like UI, big data, ETL, microservices...
- Just because it's defined as a design pattern is not a guarantee of sanity :) verify

## References

- http://www.cs.sbu.edu/dlevine/PreviousCourses/Fall%202012/CS490Fall2012/
- https://sourcemaking.com/design_patterns
