**Project Arrangement**
**The Folder structure of the project is as described below **

The Project is built using the Clean architechure pattern having 

* the Presentation Layer
* the Business Logic layer and 
* the Data layer.



Project 1 ==> **RestAPIwithAuth0.API** referencing Project (2) and Project (3)

This project is the entry point of the clients request into the system

 _Folders:_

a. **Controller Folder**: Contains the Controller classes of the APIs


Project 2 ==> **RestAPIwithAuth0.Business** referencing Project (3)
This Project contains the Business logic implemenations to drive the functional areas of the system

_Folders:_
a. Helper ===> Abstract : Contains Helper Functions
b. Interfaces: Contains the Interfaces that describes the project service functions
c. Implementation: Contains the Full implementations of the interfaces described in the (b) above


Project 3 ==> **RestAPIwithAuth0.Data** 
This Project contains the data models of the entire solutions.

_Folders:_
a. Configs: data models for configurations
b. DTOs: 
       **Requests**: contains the data transfer objects for Requests
       **Response**: contains the data transfer objects for Responses
c: Enums: data models for enumerated data/constants
d: Entities: data models for the database constructions
e: Migrations: data models for the synchronizations of the Application data models and the database data model
