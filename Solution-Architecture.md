The diagram below highlights the functional parts of the system. Each part is a microservice runs independently from each other to perform certain business functions. These services represent their respective bounded context in the DDD. <br/> <br/>
![Domain Driven Design - MSA](https://github.com/user-attachments/assets/fd26baf7-fb10-4941-acc3-f7656a031152)
<br/> <br/>
# Functional parts
## Web App UI
The web application is the frontend system. The front-end will only communicate with the different APIs in the system and has no knowledge of the technical aspect of the system. The communication happens over over HTTP protocol. <br/>

## Warehouse Service
Warehouse service is a central service that offers API that can be consumed by various services. This service has all CRUD operations implemented and can performed internally within the service. Two API endpoints are exposed to other services to consume, namely Bar Service and Drop Point Service. <br/> <br/>

## Bar Service
Is the Implementation of the Bar Bounded Context.
## Drop point Service
Is the Implementation of the the Drop Point Bounded Context

## User Management Service
Is the Implementation of the User Management Bounded Context.

### Communication Between Warehouse and Bar
For the Bar Service, it consumes the following endpoint: * /api/warehouse/replenishBar * to request replenishment from the warehouse. For this operation to be performed successfully, the communication process between Warehouse and Bar Services goes over several checks, and as follows: <br/>
- Both services must be registered in Eureka Server. <br/>
- Both Services need to create an instance of Spring Cloud Config in order to fetch their configurations. In the context of this lab project, they will fetch the API endpoints that they allowed to consume.<br/>
- As a good practice, both services should be wrapped by opossum, to prevent any cascading failures. <br/>
** For testing purposes ** 

Via Spring Cloud Config, I shared multiple API endpoints between Warehouse and Bar, so performing Get and Post operations can be demonstrated. 
•	Starting with Bar Service, it can send Get request to Warehouse service to retrieve all beverages available in warehouse. (This operation is not available beyond the scope of testing). Endpoint available for bar to perform this operation is: * /api/warehouse/getAllBeverages *. 
•	Meanwhile Warehouse Service sends Get request to Bar Service to retrieve all bars available. Endpoint for this operation : * /api/bar/getAllBars * 
In order to validate the existence of these endpoints in the Spring Cloud Config server. Locate the config folder in the server by navigating to : * C:....\config-server\src\main\resources\config * where you will find the configuration for each Microservice.



