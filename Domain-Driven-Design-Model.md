# Event Storming <br/> <br/>
![Domain_Driven_Design_-_Event_Storming](uploads/911591255c1c99cc716488b82ba82cfe/Domain_Driven_Design_-_Event_Storming.jpg)

# Strategic Design
Defines high-level structure, identifies bounded contexts, and maps their relationships to align business goals with technical implementation. Within the context of this project, the strategic design defines the Warehouse, Bar, Drop Point and User Management contexts and their interactions. <br/>
## Problem Space
The problem space breaks down the domain into sub domains, which later will be the bounded contexts within the solution space. <br/>
![Domain_Driven_Design_-_Sub-Domains](uploads/f46edc3318184fa2310ff2de51128e7e/Domain_Driven_Design_-_Sub-Domains.jpg) <br/>
## Solution Space
The Solution Space involves various strategies and patterns for designing solutions within a given domain. It involves defining APIs, workflows, and interfaces for stock management, order processing, and returns of empty bottles, ensuring seamless communication between the Warehouse, Bar, and Drop Point contexts.

### Bounded Contexts
**Part 1 :** <br/>
![Domain_Driven_Design_-_Solution_Space](uploads/b365310606acb2667c32e48942a1fa12/Domain_Driven_Design_-_Solution_Space.jpg) <br/>

#### Bounded Contexts - Context Mapping
**Part 2 :** <br/>
![Domain_Driven_Design_-_Context_Mapping_-_Part_2](uploads/a29e918e9776a9e05cee2b808fba9ed9/Domain_Driven_Design_-_Context_Mapping_-_Part_2.jpg) <br/> <br/>
**Part 3 :** <br/>
![Domain_Driven_Design_-_Context_Mapping_-_Part_3](uploads/1015d4685265284e5b8540aa95f39420/Domain_Driven_Design_-_Context_Mapping_-_Part_3.jpg) <br/>
**Part 4 :** <br/>
![Domain_Driven_Design_-_Context_Mapping_-_Part_4](uploads/a3f5e1c216e2cb96f8a2935a4231efdf/Domain_Driven_Design_-_Context_Mapping_-_Part_4.jpg)
<br/>
[Link to Published Language Document](https://git.inf.fh-dortmund.de/01/jaalk001/dmsa-sose24-teamfox/-/wikis/Published-Language-document) <br/> <br/>
# Tactical Design
## Domain Language with DDD specific stereotypes
![Domain_Driven_Design_-_Domain_Language](uploads/0e39f38bbb66e898409accbda3599f16/Domain_Driven_Design_-_Domain_Language.jpg)
## Aggregate Roots
an aggregate root is the main entity that acts as the entry point for accessing and modifying a group of related entities. Each aggregate root ensures consistency within its boundaries.<br/>
### Aggregate Roots - Warehouse
![Domain_Driven_Design_-_Tactical_Design_-_Warehouse](uploads/023cd75aa7377fc6924f3017b0f9f135/Domain_Driven_Design_-_Tactical_Design_-_Warehouse.jpg) <br/>
### Aggregate Roots - Beverage
![Tactical_Design_-_Beverage](uploads/c80b9e8a159b5dd43dca8c933f9de10e/Tactical_Design_-_Beverage.jpg) <br/>
### Aggregate Roots - Bar
![Tactical_Design_-_Bar](uploads/e9f5d2390a15235a2afda0a7d8f46026/Tactical_Design_-_Bar.jpg) <br/>

### Aggregate Roots - Order
![Tactical_Design_-_Order](uploads/bb6777e27723493551e6332620577444/Tactical_Design_-_Order.jpg) <br/>

### Aggregate Roots - Drop Point
![Tactical_Design_-_Drop_Point](uploads/2f090853b804dace018c00a0a1b538ef/Tactical_Design_-_Drop_Point.jpg) <br/>
### Aggregate Roots - User
![Tactical_Design_-_User](uploads/f389dd3b0e1a2e30b9cdc0a7fd2e0dcc/Tactical_Design_-_User.jpg) <br/>
#DDD repositories 
![Domain_Driven_Design_-_Domain_Repositories](uploads/cae132f10efaf6145e8f35de043660ed/Domain_Driven_Design_-_Domain_Repositories.jpg)