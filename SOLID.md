## SOLID 

is an acronym that represents a set of design principles for writing maintainable and scalable software. These principles were introduced by Robert C. Martin and are widely used in object-oriented programming. The SOLID principles aim to create a flexible and robust software architecture that is easy to understand, extend, and maintain. The five SOLID principles are:

### Single Responsibility Principle (SRP):

A class should have only one reason to change, meaning that it should have only one responsibility or job.
This principle encourages the idea that a class should have a single, well-defined purpose, and changes to that purpose should not affect other unrelated aspects of the system.

## Open/Closed Principle (OCP):

Software entities (e.g., classes, modules, functions) should be open for extension but closed for modification.
This implies that you can add new functionality to a system without altering the existing code. This is often achieved through the use of interfaces, abstract classes, and polymorphism.

## Liskov Substitution Principle (LSP):

Subtypes must be substitutable for their base types without altering the correctness of the program.
In other words, if a class is a subtype of another class, it should be able to replace its parent class without affecting the correctness of the program.

## Interface Segregation Principle (ISP):

A class should not be forced to implement interfaces it does not use.
This principle suggests that it is better to have several small, specific interfaces rather than a large, general one. This way, a class can implement only the interfaces that are relevant to its behavior.

## Dependency Inversion Principle (DIP):

High-level modules should not depend on low-level modules. Both should depend on abstractions.
Abstractions should not depend on details; details should depend on abstractions.
This principle promotes the use of abstractions (e.g., interfaces or abstract classes) to decouple high-level and low-level modules, making the system more flexible and easier to maintain.

### Service Locator

```C#
class MyClass{
  public void Do(){
    ILogger logger = ServiceLocator.GetService();
​  }
}
```

### Dependency Injection

```C#
class myClass{
   private ILogger logger;
     public MyClass(ILogger logger)
   {
     this.logger = logger;
   }
}
```

**Inversion of Control** - High-level modules controlled what realisation should have low-level class, design paradigm!

```C#
static void Main(){
   MyClass c = new MyClass(new ConsoleLogger());
}
```

**IoC container** - object which contain dependencies (serivces), simple IoC Container:

```C#
public static class IoCContainer
	{
		private static readonly Dictionary<Type, Type> regestredServices = new Dictionary<Type, Type>();

		public static dynamic Resolve<TKey>()
		{
			return Activator.CreateInstance(regestredServices[typeof(TKey)]);
		}

		public static void Register<TKey, TConcrete>() where TConcrete : TKey
		{
			regestredServices[typeof(TKey)] = typeof(TConcrete);
		}
	}
```

usage

```C#
{
...
  IoCContainer.Register<ILogger, ConsoleLogger>();
  ILogger logger = IoCContainer.Resolve<ILogger>();
...
}
```

Dependency injection (DI) software design pattern, which is a technique for achieving Inversion of Control (IoC) between classes and their dependencies.
Implement Dependency Inversion Principle from SOLID.
A dependency is an object that another object depends on.

 Dependency injection addresses these problems through: 
- The use of an interface or base class to abstract the dependency implementation.
- Registration of the dependency in a service container. 
  - ASP.NET Core provides a built-in service container, IServiceProvider.
- Injection of the service into the constructor of the class where it's used. 
  - The framework takes on the responsibility of creating an instance of the dependency and disposing of it when it's no longer needed.
		
 Lifetime options in .net:
- **Transient:**  Services are created each time they are requested. It gets a new instance of the injected object, on each request of this object.
- **Scoped:** Services are created on each request (once per request). 
- **Singleton:** Services are created once for the lifetime of the application. It uses the same instance for the whole application.
	
 Design services for dependency injection:

- Avoid stateful, static classes and members. Avoid creating global state by designing apps to use singleton services instead.
- Avoid direct instantiation of dependent classes within services. Direct instantiation couples the code to a particular implementation.
- Make services small, well-factored, and easily tested.
	
 The problem is with the permitted dependencies

 Do not resolve a scoped service from a singleton and be careful not to do so indirectly, 
 for example, through a transient service. 
 It may cause the service to have incorrect state when processing subsequent requests. It's fine to:

- Resolve a singleton service from a scoped or transient service.
- Resolve a scoped service from another scoped or transient service.