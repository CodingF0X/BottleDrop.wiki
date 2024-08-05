# BottleDrop - An event location management system
## Summary

BottleDrop is a distributed microservices application designed to manage beverage services at an event. It consists of four contexts (Microservices): Warehouse, Bar, Drop Point, Bar and User. The Bar microservice handles beverage stock management and visitor orders, while relying on the Warehouse for inventory replenishment. Drop Point service communicates with the Warehouse for empty bottles returns.

This repo contains a sample application based on a bottle drop system.\
The primary goal of this sample is to demonstrate several software-architecture and concepts like:

* Synchronous Microservices architecture
* MVC and N-Tiered Architecture
* Domain Driven Design (DDD)
* Circuit Breaker Pattern
* Service Discovery
* Spring Cloud Config
* Clean Architecture and SOLID principles

## Application functionality

The system should support automated as well as manual replenishment operations, where the warehouse sends beverages to the bar. Warehouse provides real time visbility of available beverages, empty bottles and record of beverages sent to bars. Each bar should be able to view its beverage stock and orders placed by guests. The application also provides functionality of returning empty bottles to the Drop Point after purchasing from the Bar. When drop point is full, it sends notification to warehouse to collect empty bottles. Each beverage is assigned a unique ID, allowing its life cycle to be tracked by all services. The journey of a beverage begins at the warehouse, where it is filled and sent to the bar. The warehouse stores the ID of each beverage sent to bars in a log to act as a record. After the beverage is consumed, it travels from the bar to the drop point and is eventually returned as an empty bottle back to the warehouse. The warehouse then stores the ID of the empty beverage in an empties record.

The domain and functionality of this application is not very complex. The system includes four bounded contexts: Warehouse, Bar, Drop Point and User Management. The system uses HTTP/REST APIs for communication between these contexts.

## Functionality

### Functional requirements 
Requirement 1 \
Unique Identifier: FR-001 \
Name: Manage Beverage Stock \
Short Description: The system must allow the warehouse to manage beverage stock, including adding, updating, and removing beverage items. \
Priority: High \
Actors/Roles: Warehouse Assistant

Requirement 2 \
Unique Identifier: FR-002 \
Name: Replenish Bar Stock \
Short Description: The system must support automated as well as manual replenishment of bar stock by allowing the warehouse to send beverages to the bar. \
Priority: High \
Actors/Roles: Warehouse Assistant, Bartender

Requirement 3 \
Unique Identifier: FR-003 \
Name: Place Order Short Description: Guests should be able to place orders for beverages at the bar, with the system tracking order details and updating stock levels accordingly. Priority: High\
Actors/Roles: Visitor, Bartender\\ 

Requirement 4 \
Unique Identifier: FR-004 \
Name: Process Empty Bottles \
Short Description: The system must allow the drop point to record empty bottles returned by guests and notify the warehouse of the empties to be collected.\
Priority: Medium \
Actors/Roles: Stockist, Guest 

Requirement 5 \
Unique Identifier: FR-005 \
Name: View Stock Levels Short \
Description: The system must provide real-time visibility into stock levels at both the warehouse and the bar.\
Priority: High \
Actors/Roles: Warehouse Asistant, Bartender 

Requirement 6\
Unique Identifier: FR-006 \
Name: View log \
Short Description: The system must provide real-time visibility into stock sent to each bar.\
Priority: low \
Actors/Roles: Warehouse Asistant 

Requirement 7 \
Unique Identifier: FR-007 \
Name: View empties \
Short Description: The system must provide real-time visibility into empties in Drop Point. \
Priority: High Actors/Roles: Stockist 

Requirement 8 \
Unique Identifier: FR-008 \
Name: Track Order History \
Short Description: The system must maintain a history of all orders placed at the bars.\
Priority: Medium \
Actors/Roles: Bartender.

Requirement 9 \
Unique Identifier: FR-009 \
Name: User Interface \
Short Description: The system must provide a user-friendly interface for managing stock, placing orders, and processing returns.\
Priority: High \
Actors/Roles: Warehouse Assistance, Bartender, Stockist, Planner, and Visitor.

### Description of the domain concepts (domain model)

bottleDrop domain model depicted as 
a UML class diagram, Use Case Diagram and Drawings with DDD-specific annotations please follow the link down below to view the DDD modeling: <br/> 
[To Domain Modeling page](https://github.com/CodingF0X/BottleDrop/wiki/Domain-Driven-Design-Model) <br/> <br/>
Down below in the architecture section we provide UML Diagrams for the system.

## Architecture design
The architecture of the bottleDrop system is designed using Domain-Driven Design principles. It includes three (integrated) bounded contexts: Warehouse, Bar, and Drop Point. Below, we provide UML class diagrams for each bounded context to illustrate their structure and relationships. Also provided UML Use Case Diagrams to demonstrate how each actor interact within their respective bounded context. <br/>
[To the UML Diagrams Page](https://github.com/CodingF0X/BottleDrop/wiki/UML-Diagrams) <br/> <br/>

## Data Modeling
In this section we demonstrate the data modeling by defining and organizing data structures and their relationships to support the requirements of the application. It includes the conceptual model, which outlines the database workload, high-level structure and relationships, and the physical model, which details the actual database design.
For more details please follow the link below: <br/>
[To Data Modeling Page](https://github.com/CodingF0X/BottleDrop/wiki/Data-Modeling)

## Implementation

### Technologies
This describes the technologies and Framowrks/libraries used to build this application.

1- Express.js : A web application framework for Node.js, designed for building web applications and APIs. It simplifies the process of handling HTTP requests, middleware integration, and routing.

2- MongoDB: A NoSQL database known for its high performance, flexibility, and scalability. It stores data in a JSON-like format called BSON, making it easy to work with data in a document-oriented manner.

3- React.js : A JavaScript library for building user interfaces, particularly single-page applications. It allows developers to create reusable UI components and manage the state of those components efficiently.

4- Redux: A state management library for JavaScript applications, often used with React. It centralizes application state in a single store, making state changes predictable and easier to debug.

5- Redux Toolkit: A set of tools and best practices for efficient Redux development. It simplifies configuration, reduces boilerplate code, and includes utilities for common tasks like state slicing and middleware integration.

6- Eureka:  A service discovery tool developed by Netflix for locating services in a distributed system. It helps microservices find and communicate with each other without hardcoding their locations.

7- Eureka-js-client: A JavaScript client for integrating with Netflix Eureka service discovery. It allows Node.js applications to register with and discover other services in a microservices architecture.

8- opossum: A JavaScript library implements Circuit breaker pattern which is used in microservices architecture to prevent cascading failures. It monitors remote service calls and stops making requests to a failing service, providing a fallback option until the service recovers.

9- N-Tiered architectural pattern: A software architecture model that separates an application into logical layers, typically including presentation, business logic, and data access layers. This separation promotes maintainability and scalability.

10- Microservice architecture pattern: An architectural style where an application is composed of small, independent services that communicate over network protocols. Each service is designed to handle a specific business function, promoting flexibility and resilience.

11- MVC architectural pattern was used: The Model-View-Controller pattern separates an application into three interconnected components: Model (data), View (UI), and Controller (business logic). This separation improves organization and modularity.
.

12- Docker: A platform for developing, shipping, and running applications inside lightweight, portable containers. Docker containers package an application with its dependencies, ensuring consistent environments across development, testing, and production.

13- MongoDB Atlas: cloud database service for MongoDB, it provides features like global distribution, high availability, and performance monitoring.

14- Spring Cloud Config: provides a central place to manage external properties for applications across all environments. This helps in maintaining consistency and reducing duplication.

15- Spring Boot: Spring Boot is an extension of the Spring framework that simplifies the process of creating standalone, production-grade Spring applications by reducing the amount of boilerplate configuration.

16- Resilience4J: is a spring boot library which implements Circuit Breaker design pattern prevents repeated execution of failing operations by transitioning to an "OPEN" state after a set failure threshold. This allows the service time to recover before testing again in a "HALF-OPEN" state, enhancing application resilience.

17- PostgreSQL: is an advanced open-source relational database management.

### Solution architecture

[Link to Solution Architecture Page](https://github.com/CodingF0X/BottleDrop/wiki/Solution-Architecture)


## Development Flow
![Planning - Workflow](https://github.com/user-attachments/assets/5f92e08d-64f0-4c5a-a0b6-c8e15019bc70)