
# Conceptual Data Modeling <br/>
## Database Workload
Understanding workload helps in deciding on the relationship between entities. Based on the relationship we can also decide to reference or embed documents.<br/> <br/>
Read Operations: Retrieving documents from the Database. <br/>
Write Operations: Adding new docuemnts to the database or updating or deleting documents.<br/><br/>
![Conceptual Data Model - Workload](https://github.com/user-attachments/assets/d91ca744-5a15-41cf-b017-1023113cf9c0) <br/><br/>
## Conceptual Data Model
The conceptual model defines the high-level entities and relationships within the system. <br/> <br/>
![Conceptual Data Model - Conceptual Model](https://github.com/user-attachments/assets/d000fe74-9f26-47f2-b8f7-387bc193db20)<br/><br/>
## Physical Data Model
The physical model specifies how data is stored in the database. It translates the conceptual model into actual database structures. In MongoDB, and based on the workload we decide whether to use embedded documents or references for relationships. <br/> <br/>
![Physical Data Model](https://github.com/user-attachments/assets/82cdc72e-88bc-43b4-8b83-bb6808366cbe)