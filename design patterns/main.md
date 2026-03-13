# Design Patterns

## Creational Patterns

1. **Singleton** - Ensures a class has only one instance and provides global access to it
2. **Factory Method** - Defines an interface for creating objects but lets subclasses decide which class to instantiate
3. **Abstract Factory** - Provides an interface for creating families of related or dependent objects without specifying their concrete classes
4. **Builder** - Separates the construction of a complex object from its representation
5. **Prototype** - Specifies the kinds of objects to create using a prototypical instance, and creates new objects by copying this prototype

## Structural Patterns

1. **Adapter** - Allows incompatible interfaces to work together by wrapping an existing class with a compatible interface
2. **Decorator** - Adds responsibilities to objects dynamically without modifying their structure
3. **Facade** - Provides a unified interface to a set of interfaces in a subsystem
4. **Composite** - Composes objects into tree structures to represent part-whole hierarchies
5. **Proxy** - Provides a surrogate or placeholder for another object to control access to it
6. **Bridge** - Decouples an abstraction from its implementation so that the two can vary independently
7. **Chain of Responsibility** - Passes requests along a chain of handlers until one handles the request

## Behavioral Patterns

1. **Observer** - Defines a dependency between objects so that when one object changes state, all its dependents are notified
2. **Strategy** - Defines a family of interchangeable algorithms and lets them vary independently
3. **Command** - Encapsulates a request as an object, thereby allowing for parameterization and queuing
4. **State** - Allows an object to alter its behavior when its internal state changes
5. **Template Method** - Defines the skeleton of an algorithm in a base class, allowing subclasses to provide specific steps
6. **Visitor** - Separates an algorithm from the object structure it operates on
7. **Interpreter** - Defines a grammatical representation for a language and provides an interpreter to deal with this grammar

## concurrency patterns

1. **Producer-Consumer** - Decouples data production from data consumption using a shared buffer
2. **Singleton (Thread-Safe)** - Ensures thread-safe instantiation of a single instance
