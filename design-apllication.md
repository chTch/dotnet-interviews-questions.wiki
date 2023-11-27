## Application Integration Options

Application integration involves connecting different software applications and systems to function together seamlessly.

1. APIs (Application Programming Interfaces):
    - **RESTful APIs**: Representational State Transfer is an architectural style that uses standard HTTP methods for communication. It is widely used due to its simplicity and scalability.
    - **SOAP APIs**: Simple Object Access Protocol is a protocol for exchanging structured information in web services. It uses XML as its message format.
    - **GraphQL APIs**: A query language for APIs that allows clients to request only the data they need. It provides a more efficient and flexible alternative to RESTful APIs in some cases.
2. Message Brokers:
    - **Apache Kafka**: A distributed event streaming platform that can be used as a message broker. It is highly scalable and fault-tolerant.
    - **RabbitMQ**: An open-source message broker that supports multiple messaging protocols, including Advanced Message Queuing Protocol (AMQP) and MQTT.
3. Enterprise Service Bus (ESB):
    - **MuleSoft Anypoint Platform, Apache ServiceMix**: ESBs provide a middleware layer that allows different applications to communicate with each other by translating messages from one format to another.
4. Data Integration Platforms:
    - **Apache Nifi, Talend, Informatica**: These platforms enable the integration and transformation of data between different systems. They often provide visual tools for designing data flows.
5. Webhooks:
    - **HTTP callbacks**: Webhooks allow one system to send real-time data to another system when a specific event occurs. This is often used for event-driven architectures.
6. Middleware:
    - **IBM MQ, Oracle Fusion Middleware**: Middleware solutions provide a set of services and capabilities that facilitate communication and data exchange between different applications.
7. Database Replication:
    - **MySQL Replication, Oracle Data Guard**: Replicating databases across different systems can be a form of integration, ensuring that data is synchronized between different instances.
8. Cloud-based Integration Platforms:
    - **Azure Logic Apps, AWS Step Functions**: These are cloud services that provide pre-built connectors and tools for integrating various applications and services in a cloud environment.
9. Custom Code Integration:
    - **Custom scripts, libraries, or connectors**: In some cases, custom code may be written to integrate specific applications that don't have native integration options.
10. File Transfer:
    - **FTP, SFTP, SCP**: For simple integrations, especially when dealing with batch processing, file transfer protocols can be used to exchange data between systems.

## High cohesion / low coupling

"High cohesion" and "low coupling" are principles in software design that contribute to the development of modular, maintainable, and scalable systems. 

### High Cohesion:

**Definition**: Cohesion refers to the degree to which the elements (e.g., functions, classes, modules) within a module are related to one another.
High Cohesion: A module exhibits high cohesion when its elements are strongly related and work together to achieve a common purpose or functionality.
**Example**: A class that handles only database operations (e.g., insert, update, delete) and has methods related to those operations has high cohesion.

**Advantages of High Cohesion:**

Easier to understand and maintain because related code is grouped together.
Changes in one part of the module are less likely to impact other parts.
Encourages code reusability as focused and specialized modules can be used in different contexts.

### Low Coupling:

**Definition**: Coupling refers to the degree of dependence between different modules or components in a system.
**Low Coupling**: Low coupling means that modules are independent of each other, and changes in one module have minimal impact on others.
**Example**: If Module A sends data to Module B, low coupling would mean that Module B is not tightly dependent on the internal details of Module A.

**Advantages of Low Coupling:**

- Changes in one module are less likely to affect other modules, promoting system stability.
- Modules can be developed, tested, and maintained independently, making it easier to scale development efforts.
- Encourages flexibility and adaptability as components can be replaced or modified without affecting the entire system.

### Relation between High Cohesion and Low Coupling:

- High cohesion and low coupling are often pursued together because they complement each other in creating modular and robust systems.
- Modules with high cohesion tend to have low coupling, as the elements within a module work closely together but have minimal dependencies on elements outside the module.
- Achieving both high cohesion and low coupling leads to a modular design that is easier to understand, maintain, and extend.

**Tips for Achieving High Cohesion and Low Coupling:**

- Encapsulate related functionality within modules or classes.
- Define clear and limited responsibilities for each module or class.
- Minimize dependencies between modules by using well-defined interfaces.
- Use design patterns and principles such as the Single Responsibility Principle (SRP) and the Dependency Inversion Principle (DIP) to guide the design.

## Decoupling techniques

Decoupling is a design principle that aims to reduce dependencies between different components or modules in a system. 

1. Interfaces:
    - Define clear and well-documented interfaces for modules. This allows different modules to communicate through standardized contracts without needing to know the internal details of each other.
2. Abstraction:
    - Use abstraction to hide the implementation details of a component. This allows changes to be made to the underlying implementation without affecting the components that depend on it.
3. [Dependency Injection](SOLID#dependency-injection):
    - Instead of hardcoding dependencies within a module, inject them from the outside. This reduces the module's reliance on specific implementations and makes it easier to swap out components.
4. [Inversion of Control (IoC) Containers](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles#dependency-inversion):
    - IoC containers manage the creation and lifetime of objects, allowing dependencies to be injected automatically. This promotes a loosely coupled design by removing the responsibility of object creation from the components.
5. Event-Driven Architecture:
    - Use events to enable communication between different parts of a system without direct dependencies. Components can subscribe to events and react to changes, promoting a more decoupled and asynchronous communication model.
6. Message Queues:
    - Introduce message queues to decouple the sender and receiver of messages. This allows different parts of a system to communicate asynchronously without direct connections.
7. Publish-Subscribe Pattern:
    - Implement the publish-subscribe pattern, where components can subscribe to events or messages without knowing the source. This promotes loose coupling by allowing components to react to changes without direct dependencies.
8. Service-Oriented Architecture (SOA):
    - Decompose a system into independent services that communicate through well-defined interfaces. Each service is a separate entity with its own database and functionality, reducing dependencies between services.
9. Microservices Architecture:
    - Similar to SOA, microservices architecture breaks down a system into small, independent services. Each microservice is responsible for a specific business capability and communicates with other microservices through APIs.
10. [Adapter Pattern](Paterns#adapter-vs-proxy):
    - Use the adapter pattern to convert the interface of a class into another interface that a client expects. This allows components with incompatible interfaces to work together.
11. [Proxy Pattern](Paterns#adapter-vs-proxy):
    - Introduce a proxy between components to control access, provide additional functionality, or act as a placeholder. This can help in decoupling the client from the real subject.
12. Data Transfer Objects (DTOs):
    - Use DTOs to transfer data between different layers of an application. This helps decouple the data structure from the internal implementation.
13. Mocking and Stubs:
    - During testing, replace dependencies with mock objects or stubs. This allows testing components in isolation, reducing the impact of changes on other parts of the system.