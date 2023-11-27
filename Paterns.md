## GOF (Gang of Four) Design patterns:

### Creational Patterns 

- Creational patterns provide ways to instantiate single objects or groups of related objects.

	- **Abstract Factory**. The abstract factory pattern is used to provide a client with a set of related or dependant objects. 
		The "family" of objects created by the factory are determined at run-time.
	
	- **Builder**. The builder pattern is used to create complex objects with constituent parts that must be created in the same order or using a specific algorithm. 
		An external class controls the construction algorithm.
	
	- **Factory Method**. The factory pattern is used to replace class constructors, abstracting the process of object generation 
		so that the type of the object instantiated can be determined at run-time.
		
	- **Prototype**. The prototype pattern is used to instantiate a new object by copying all of the properties of an existing object, 
		creating an independent clone. This practise is particularly useful when the construction of a new object is inefficient.
	
	- **Singleton**. The singleton pattern ensures that only one object of a particular class is ever created. 
		All further references to objects of the singleton class refer to the same underlying instance.

### Structural Patterns  

- Structural patterns provide a manner to define relationships between classes or objects.

	- **Adapter**. The adapter pattern is used to provide a link between two otherwise incompatible types 
		by wrapping the "adaptee" with a class that supports the interface required by the client.

	- **Bridge**. The bridge pattern is used to separate the abstract elements of a class from the implementation details, 
		providing the means to replace the implementation details without modifying the abstraction.
		
	- **Composite**. The composite pattern is used to create hierarchical, recursive tree structures of related objects 
		where any element of the structure may be accessed and utilised in a standard manner.
		
	- **Decorator**. The decorator pattern is used to extend or alter the functionality of objects at run-time by wrapping them in an object of a decorator class. 
		This provides a flexible alternative to using inheritance to modify behaviour.
		
	- **Facade**. The facade pattern is used to define a simplified interface to a more complex subsystem.
	
	- **Flyweight**. The flyweight pattern is used to reduce the memory and resource usage for complex models containing many hundreds, 
		thousands or hundreds of thousands of similar objects.
		
	- **Proxy**. The proxy pattern is used to provide a surrogate or placeholder object, which references an underlying object. 
		The proxy provides the same public interface as the underlying subject class, adding a level of indirection by accepting requests from a client object 
		and passing these to the real subject object as necessary.

### Behavioral Patterns 

- Behavioural patterns define manners of communication between classes and objects.
	
	- **Chain of Responsibility**. The chain of responsibility pattern is used to process varied requests, each of which may be dealt with by a different handler.
	
	- **Command**. The command pattern is used to express a request, including the call to be made and all of its required parameters, in a command object. 
		The command may then be executed immediately or held for later use.
		
	- **Interpreter**. The interpreter pattern is used to define the grammar for instructions that form part of a language or notation, 
		whilst allowing the grammar to be easily extended.
		
	- **Iterator**. The iterator pattern is used to provide a standard interface for traversing a collection of items 
		in an aggregate object without the need to understand its underlying structure.
		
	- **Mediator**. The mediator pattern is used to reduce coupling between classes that communicate with each other. 
		Instead of classes communicating directly, and thus requiring knowledge of their implementation, the classes send messages via a mediator object.
		
	- **Memento**. The memento pattern is used to capture the current state of an object and store it in such a manner 
		that it can be restored at a later time without breaking the rules of encapsulation.

	- **Observer**. The observer pattern is used to allow an object to publish changes to its state. Other objects subscribe to be immediately notified of any changes.

	- **State**. The state pattern is used to alter the behaviour of an object as its internal state changes. 
		The pattern allows the class for an object to apparently change at run-time.

	- **Strategy**. The strategy pattern is used to create an interchangeable family of algorithms from which the required process is chosen at run-time.

	- **Template Method**. The template method pattern is used to define the basic steps of an algorithm and allow the implementation of the individual steps to be changed.

	- **Visitor**. The visitor pattern is used to separate a relatively complex set of structured data classes from the functionality that may be performed upon the data that they hold.

## Adapter vs Proxy

### Adapter Pattern:

Purpose:

**Intent**: The Adapter pattern allows the interface of an existing class to be used as another interface. It is often used to make existing classes work with others without modifying their source code.
Key Components:
- **Target**: This is the interface that the client expects.
- **Adaptee**: This is the class that needs to be adapted to the Target interface.
- **Adapter**: This is the class that bridges the Adaptee to the Target interface.

Example Scenario:

Suppose you have an old system that uses a class with a specific interface, and you want to use this class in a new system that expects a different interface. You can create an adapter class that implements the new interface and delegates calls to the old class.

### Proxy Pattern:

Purpose:

**Intent**: The Proxy pattern provides a surrogate or placeholder for another object to control access to it. It is often used for controlling access, adding functionality, or deferring the instantiation of the real object.
Key Components:
- **Subject**: This is the interface that both the RealSubject and Proxy classes implement.
- **RealSubject**: This is the real object that the Proxy represents. The Proxy forwards requests to the RealSubject, but it can add additional functionality.
- **Proxy**: This is the class that acts as a surrogate for the RealSubject. It controls access to the RealSubject, adding behavior if necessary.

Example Scenario:

Consider a scenario where you have a large and resource-intensive object, and you want to control access to it. You can create a Proxy that creates the RealSubject only when necessary, performs logging, security checks, or other operations before delegating the request to the RealSubject.

### Key Differences:

1. Purpose:
    - **Adapter**: It is used to make two existing interfaces work together.
    - **Proxy**: It is used to control access to an object, add functionality, or defer its instantiation.
2. Relationship with Real Object:
    - **Adapter**: Acts as a bridge between two incompatible interfaces.
    - **Proxy**: Acts as a placeholder for another object, controlling access to it.
3. Modification vs. Control:
    - **Adapter**: Modifies the interface of an existing class.
    - **Proxy**: Controls access to the real object but doesn't necessarily modify its interface.

In summary, while the Adapter pattern focuses on making two interfaces work together, the Proxy pattern is more about controlling access to an object and providing additional functionality.

## Factory method vs Abstract factory

### Factory Method Pattern:
**Purpose:**
- **Intent**: The Factory Method pattern defines an interface for creating an object but lets subclasses alter the type of objects that will be created. It promotes loose coupling by allowing a class to delegate the responsibility of instantiating its objects to its subclasses.

[Code](https://deviq.com/design-patterns/factory-method-pattern)

### Key Components:
- **Creator**: Declares the factory method, which returns an object of a type (usually an interface) declared in the` Creator`.
- **ConcreteCreator**: Implements the factory method to create an instance of a concrete product.
- **Product**: The interface or abstract class that represents the objects created by the factory method.
- **ConcreteProduct**: The class that implements the `Product` interface or extends the abstract class.

### Example Scenario:
Consider a framework for document creation. The abstract Document class defines a method createPage(), and concrete subclasses like Resume or Report provide their own implementation of this method to create specific pages.

### Abstract Factory Pattern:
**Purpose:**
- **Intent**: The Abstract Factory pattern provides an interface for creating families of related or dependent objects without specifying their concrete classes. It helps ensure that the created objects are compatible and can work together.

[Code](https://deviq.com/design-patterns/abstract-factory-pattern)

### Key Components:
- **AbstractFactory**: Declares a set of methods for creating each type of product within a family of products.
- **ConcreteFactory**: Implements the methods declared in the `AbstractFactory` to create specific product objects.
- **AbstractProduct**: Declares an interface for a type of product.
- **ConcreteProduct**: Implements the `AbstractProduct` interface, representing a specific product.
- **Client**: Uses the `AbstractFactory` and `AbstractProduct` interfaces to create families of related objects.

### Example Scenario:
Consider a GUI library where you need to create a set of related UI elements, such as buttons, text boxes, and checkboxes, for different platforms (e.g., Windows, macOS). An abstract factory can define methods to create buttons and text boxes, and concrete factories for each platform can provide their own implementations of these methods.

### Key Differences:
1. **Scope:**
    - **Factory Method**: Creates a single object, and its subclasses provide the specific implementation.
    - **Abstract Factory**: Creates families of related or dependent objects, and its subclasses provide the specific implementations for each product in the family.
2. **Number of Products:**
    - **Factory Method**: Typically creates one product.
    - **Abstract Factory**: Creates multiple related products.
3. **Client Interaction:**
    - **Factory Method**: The client directly calls the factory method to create an object.
    - **Abstract Factory**: The client uses the abstract factory interface, which creates families of related objects.
4. **Dependency:**
    - **Factory Method**: The client depends on the abstract class and the concrete subclass.
    - **Abstract Factory**: The client depends on the abstract factory and the abstract product interfaces.