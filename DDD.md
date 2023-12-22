## Domain-Driven Design (DDD)

is an approach to software development that emphasizes the importance of understanding and modeling the business domain of the software application. 
DDD provides a set of principles, patterns, and practices to help developers build software systems that reflect the real-world problem domain more accurately and effectively.

Key concepts and patterns in Domain-Driven Design include:

**Ubiquitous Language:**

DDD encourages the development team to establish a common, shared vocabulary that is used consistently across the development process. This "ubiquitous language" ensures that both developers and non-developers have a clear and common understanding of the domain concepts.

**Bounded Context:**

A Bounded Context is a specific boundary within which a particular model or set of terms applies. Different parts of a system may have different models, and the boundaries help manage the complexity by clearly defining where a particular model is valid.

**Entities and Value Objects:**

DDD distinguishes between entities, which have a distinct identity and are defined by their attributes, and value objects, which are objects without an identity and are defined solely by their attributes.

**Aggregates:**

Aggregates are clusters of related entities and value objects that are treated as a single unit. They have a well-defined boundary and a root entity that acts as the entry point for any interactions with the aggregate.

**Repositories:**

Repositories are responsible for accessing and persisting aggregates. They provide a way to abstract the data access code, allowing the domain layer to work with aggregates without being concerned with the underlying data storage details.

**Services:**

Services are used to model domain logic that doesn't naturally fit into entities or value objects. They encapsulate operations and behavior that aren't a natural part of the responsibilities of a specific entity.

**Domain Events:**

Domain events represent meaningful state changes within the domain. They are used to communicate between different parts of the system and can trigger further actions.

**Modules:**

DDD promotes organizing the codebase into modules that reflect the structure of the business domain. Each module encapsulates related concepts, entities, and services.

Domain-Driven Design is not a one-size-fits-all solution, and its applicability may vary depending on the complexity and nature of the software project. 
However, it provides a valuable set of principles and patterns that can help developers build more maintainable, flexible, and understandable software systems.

# DDD from Milan Janovic

1. Bounded Contexts

Instead of having one large and complex domain - you split it into smaller, more manageable parts. Each part has its distinct model and boundaries. Bounded contexts prevent conflicts and confusion by isolating different parts of the domain.

2. Anti-Corruption Layer:

Protects a bounded context from outside influence. These can be external systems or domains that use different models. It ensures that the internal model remains clean and unaffected.

3. Entities

An entity in the domain:

- Has a distinct identity

- Can change over time

Entities are the core building blocks of a domain model.

4. Value Objects

Value objects:

- Immutable

- No distinct identity

- Represented by values

We use Value objects to model properties of entities or other domain concepts.

5. Aggregates

Aggregates group related entities and value objects into a single unit of consistency.

The root entity is a gateway to access and change the objects inside.

Its purpose is to maintain data consistency within a bounded context.

6. Domain events

Domain events represent significant state changes within the domain. They communicate changes and trigger actions within the application or between bounded contexts. 
Important: naming in past tense.

7. Factories

Factories are responsible for creating complex domain objects. They encapsulate the logic required to create these objects and ensure they are in a valid state.

8. Services

Domain services contain domain rules that don't belong to any entities. They are stateless and operate on the domain model to perform specific tasks. You can inject repositories or factories to fetch any data you need. Some people will be against this, but I think it's acceptable.

As long as you depend on abstractions.

9. Repositories

Repositories provide a way to access and manage aggregates (or entities). They are a bridge between the application code and the data storage. Why do I love using repositories? They help me write more testable code. 

## Diagram

TBD

## Clean Architecture

TBD