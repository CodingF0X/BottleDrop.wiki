# Event Storming <br/> <br/>
![Domain Driven Design - Event Storming](https://github.com/user-attachments/assets/8c2c9a6a-f540-4609-9842-1f5066e74141)


# Strategic Design
Defines high-level structure, identifies bounded contexts, and maps their relationships to align business goals with technical implementation. Within the context of this project, the strategic design defines the Warehouse, Bar, Drop Point and User Management contexts and their interactions. <br/>
## Problem Space
The problem space breaks down the domain into sub domains, which later will be the bounded contexts within the solution space. <br/> <br/>
![Domain Driven Design - Sub-Domains](https://github.com/user-attachments/assets/9059784b-b9b2-40b5-8372-2f25d8b49218)
 <br/>
## Solution Space
The Solution Space involves various strategies and patterns for designing solutions within a given domain. It involves defining APIs, workflows, and interfaces for stock management, order processing, and returns of empty bottles, ensuring seamless communication between the Warehouse, Bar, and Drop Point contexts. <br/> <br/>


### Bounded Contexts
**Part 1 :** <br/> <br/>
![Domain Driven Design - Solution Space](https://github.com/user-attachments/assets/aef580a8-31eb-4919-bf9a-490947972e0f) <br/>
<br/> <br/>
#### Bounded Contexts - Context Mapping
**Part 2 :** <br/>
![Domain Driven Design - Context Mapping - Part 2](https://github.com/user-attachments/assets/48bb9a94-9b1e-43cd-aa0c-8e1995ac200d)
**Part 3 :** <br/>
![Domain Driven Design - Context Mapping - Part 3](https://github.com/user-attachments/assets/568ea9c1-5aca-42b9-8aed-707352bba17a) <br/> <br/>
**Part 4 :** <br/>
![Domain Driven Design - Context Mapping - Part 4](https://github.com/user-attachments/assets/dfe0920a-66b3-4f06-8ab4-bd3486217536)<br/>
[Link to Published Language Document](https://git.inf.fh-dortmund.de/01/jaalk001/dmsa-sose24-teamfox/-/wikis/Published-Language-document) <br/> <br/>
# Tactical Design
## Domain Language with DDD specific stereotypes <br/>
![Domain Driven Design - Domain Language](https://github.com/user-attachments/assets/ad2036c0-920c-4c85-a27c-2fcb487d51db) <br/>
## Aggregate Roots
an aggregate root is the main entity that acts as the entry point for accessing and modifying a group of related entities. Each aggregate root ensures consistency within its boundaries.<br/>
### Aggregate Roots - Warehouse
![Domain Driven Design - Tactical Design - Warehouse](https://github.com/user-attachments/assets/33cd588e-9cec-4ed1-830b-70ad9391af2a)<br/>
### Aggregate Roots - Beverage
![Tactical Design - Beverage](https://github.com/user-attachments/assets/2c42c8ff-9350-4bf9-9a12-12f2062205fa) <br/>
### Aggregate Roots - Bar
![Tactical Design - Bar](https://github.com/user-attachments/assets/4d90fe2a-f05b-49df-a025-96bb08073f35) <br/>

### Aggregate Roots - Order
![Tactical Design - Order](https://github.com/user-attachments/assets/7a786b2c-be23-47fc-89b7-7cafd313f889) <br/>

### Aggregate Roots - Drop Point
![Tactical Design - Drop Point](https://github.com/user-attachments/assets/9c05ca27-e214-4b96-9687-dbf32d8cff4c) <br/>
### Aggregate Roots - User
![Tactical Design - User](https://github.com/user-attachments/assets/c1241976-3461-472c-bcef-0077ffdb0f03) <br/>
#DDD repositories 
![Domain Driven Design - Domain Repositories](https://github.com/user-attachments/assets/b86b688a-d01f-4e90-ac43-33772b5dc045)