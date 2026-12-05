## What is Software Architecture?

Software architecture is a set of principles that guide the design and structure of a software system.

## Monolith Architecture

Monolithic architecture is a where all the components of the application are built as the single unit. (which is tightly coupled)

![Monolithic Architecture](../assets/monolithic-architecture.png)

## Modular Monolith Architecture

Modular monolith architecture is where the application is divided into modules and each module is a separate unit.

Since all the modules present in the same service but each modules are independent of each other.

![Modular Monolith Architecture](../assets/modular-monolith-architecture.png)

## Microservices Architecture

Microservices architecture is where the application is divided into multiple services and each service is a separate unit.

![Microservices Architecture](../assets/micro-service.png)

## Service-Oriented Architecture (SOA)

Service-Oriented Architecture (SOA) is a architectural pattern that organizes applications into loosely coupled services. So each service is independent and can be developed, deployed, and scaled independently and multiple clients can consume the same service. like mobile, web, etc.

![Service-Oriented Architecture (SOA)](../assets/SOA.png)

## Event-Driven Architecture (EDA)

Event-Driven Architecture (EDA) is a architectural pattern instead of calling every services for the operation we have a event manager which is basically kafka/rabbitmq once any event triggred all the event listeners services will execute

![Event-Driven Architecture (EDA)](../assets/message-queue.png)

## Serverless Architecture

- Serverless Architecture means instead of buying a virtual machine in the cloud and managing it. We just wirte the logics and deploy the code in the cloud provider's platform like AWS Lambda, Google Cloud Functions, etc. so we dont have to maintain the server things. And also serverless architecture provide pay per use pricing model.

- The request from the client directly reaches the cloud provider.

- The serverless means not there is no server but there is a server but we dont have to manage it.

![Serverless Architecture](../assets/serverless-architecture.png)

## Layered Architecture

Layered architecture is a architectural pattern where the application is divided into multiple layers and each layer is responsible for a specific functionality.

1. Presentation Layer (UI Layer)
2. Business Logic Layer (Service Layer)
3. Data Access Layer (Repository Layer)
4. Database Layer

## Hexagonal Architecture

- Hexagonal Architecture is architecture pattern where the application is independent of the external technologies like database, message queue, etc. and the external systems are dependent on the application.

- The heart of the hexagonal architecture is dependency direction which we can easily migrate our tech stack

- For example if we have the postgres database but we need to change it to mongo db then we need to change the every logics. so we just divide that application logic with external systems using ports and adapters.

- Port - Interface that defines the contract between the application and the external system.

- Adapter - Implementation of the port that connects the application to the external system.

Since the application is the core using port and adapter we connect things so there are two types of things:

1. Inbound Adapters - These are the adapters that are used to connect the application to the external systems. like HTTP, REST, GraphQL, etc. since those are the thing which is coming to our application which is comming in so its called inbound.

2. Outbound Adapters - These are the adapters that are used to connect the external systems to the application. like Database, Message Queue, etc. since those are the thing which is going out from our application so its called outbound.

![Hexagonal Architecture](../assets/hexagonal-architecture.png)

## Clean Architecture

Same as Hexagonal Architecture but more focus on the business logic and separation of concerns.

## Onion Architecture

Same as Clean Architecture but more focus on the business logic and separation of concerns.

## DDD (Domain-Driven Design)

Instead of focusing on the layers we focus on the domain and business logic.

Examples:

- What if the order got cancelled after shipped?
- What if non Authenticated user tries to access the order?
- What if the order got returned after shipped?

See we are focusing on the domain and business logic not the layers.
