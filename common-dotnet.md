## .Net framework vs Core vs Standart

.NET Framework consists of two major components:

* **Common language runtime (CLR)** – which handles the execution of applications
*  **Base Class Library (BCL)** – which provides a library of tested and reusable code that developers can use in their applications

 The code written in any .NET supported language is compiled into a special language called Intermediate Language (IL) 
 and stored in assembly files. 
 When an application runs, the CLR takes the assembly and turns it into machine code through a process called just-in-time (JIT) compilation.

pros:
- support many languages
cons:
- windows only platform
- IIS only
		
## .Net Core:
 
open-source and cross-platform implementation of .NET and Microsoft accepts third party contributions
pros:
- developed from scratch
- modular architecture
- can run multiple architectures, including x64, x86, and ARM
- used with Docker
- IIS, Kestrel (lightweight web server) 
		
 **Standard**:
- a formal specification of .NET APIs
- after .Net 5 was removed, due to included to the .net Core
	
## async await

 Asynchrony is a part of concurrency task, builds on Task-based Asynchronous Pattern (TAP) and async/await keywords on methods.
 other part is parallelism can be using the Task Parallel Library.

 two cases:
	-  I/O-bound needs (such as requesting data from a network, accessing a database, or reading and writing to a file system)
		await an operation that returns Task or Task<T> inside of any async method
	-  CPU-bound code, such as performing an expensive calculation
		used Task.Run() that started background thread 

 the compiler transforms your code into a state machine that keeps track of things like 
 yielding execution when an await is reached and resuming execution when a background job has finished.
 

** webfroms vs mvc
 
 mvc:
	- MVC focuses on separation of concern
	- There is no ViewState for state management in View.
	- partial view
	-  easy to use JavaScripts/CSS
	
 web form: 
 It was an attempt to transfer windows forms approach to the web.
	- Web form based on functions and page behind code, i.e., there is code behind page for each view. 
		You have to write code in that class related to this view only.
	- Viewstate is used to maintain state of form in view. This also makes page heavy.
	- user controls
	

	
** GC - Dispose pattern (IDisposable)

 Garbage collector (GC) is a process that automatically manages memory in .NET Framework, 
 freeing up memory that is no longer needed by your program. 
 It periodically checks the memory usage of your program and automatically removes objects 
 that are no longer being used, freeing up that memory for other objects to use. 
 This process happens in the background and is transparent.
 
 IDisposable is an interface in C# that provides a mechanism for releasing unmanaged resources such as file handles, 
 database connections, network connections, and so on. When an object implements IDisposable, 
 it means that the object has unmanaged resources that need to be released when the object is no longer needed.

 The IDisposable interface has a single method called Dispose(). 
 When the Dispose() method is called on an object that implements IDisposable, 
 it releases the unmanaged resources associated with that object. 
 It's important to call Dispose() on objects that implement IDisposable when they are no longer needed to avoid memory leaks and other issues. 
 In C#, you can use the using statement to automatically call Dispose() on an object that implements IDisposable, 
 which makes it easy to ensure that unmanaged resources are properly released.

** Interfaces vs Abstract classes
 In C#, both interfaces and abstract classes are used to define contracts that can be implemented by other classes.
 
 Interface 
	- It only defines the method and property signatures.
	- A class can implement multiple interfaces, multiple inharitance
	- all members are publilc
	- cannot have constructors
	- Interfaces are useful when you want to define a common behavior that can be implemented by different classes. 
		They are also useful when you want to provide a way for unrelated classes to share common functionality.
 
 Abstract class
	- An abstract class is a class that cannot be instantiated on its own. It can contain implementation code for some of its methods, 
		but it can also declare abstract methods that must be implemented by any concrete subclass. 
		It can also have fields, properties, and events.
	- inherit from one abstract class. Abstract classes are inherited implicitly, 
		which means that the subclass inherits all the members of the abstract class.
	- can have different access modifiers, including public, protected, internal, and private.
	- can have constructors, but they cannot be instantiated directly
	- Abstract classes are useful when you want to provide a base implementation for a family of related classes. 
		They are also useful when you want to define a class that cannot be instantiated on its own, but can be used as a base class for other classes.
		
** Authentication vs Authorization
 Authentication ensures that a user is who they claim to be, 
 while, Authorization determines whether the user has the necessary permissions or rights to perform a specific action. 
 
 Main used ASP.NET Core Identity membership system.
 ASP.NET Core also supports using external authentication providers to let users sign in via OAuth 2.0 flows. 
 
 In all cases, you must complete an application registration procedure that is vendor dependent and that usually involves:
	Getting a Client Application ID.
	Getting a Client Application Secret.
	Configuring a redirection URL, that's handled by the authorization middleware and the registered provider
	Optionally, configuring a sign-out URL to properly handle sign out in a Single Sign On (SSO) scenario. 
	

** ORM benefits
 The Entity Framework is an Object-Relational Mapping (ORM) framework that allows developers to work with relational databases in an object-oriented fashion. 
 Here are some benefits of using Entity Framework or any ORM:

	- Increased productivity: ORM tools like Entity Framework can help increase developer productivity by allowing them to work with databases 
		using familiar object-oriented concepts rather than having to write SQL code for every database operation.

	- Reduced development time: With an ORM tool, developers can create a database schema and mapping to entities quickly and easily. 
	This reduces the amount of time spent on writing complex SQL queries or database migrations.

	- Improved code maintainability: ORM tools like Entity Framework make it easier to manage changes to the data model 
		by providing an abstraction layer between the database and application. This makes it easier to make changes 
		to the database schema without affecting the code that accesses it.

	- Improved data access performance: ORM tools like Entity Framework can help improve data access performance by caching data, 
		optimizing queries, and reducing the number of round-trips to the database.

	- Better security: ORM tools can help protect against SQL injection attacks by providing a safe way to pass parameters to the database.

	- Cross-platform compatibility: Many ORM tools, including Entity Framework, can work with multiple database platforms, 
		making it easier to write applications that can be deployed across different environments.

Overall, Entity Framework and other ORM tools can simplify database interactions, improve productivity, and help create more maintainable and secure applications.