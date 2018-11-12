# Solution Architecture
The solution design for this campsite involves a REST full API implemented with microservices.
Each microservice will be built using Java 8, Spring boot and an embebed H2 Database filepersisted.

![Solution Architecture](https://image.ibb.co/nK3NFA/Selection-080.png)

# Service Architecture
The high level architecture design will involves an MVC pattern.

The manager classes have an Strategy pattern implemented for each required action

![Service Architexture](https://image.ibb.co/miy3oV/Selection-078.png)
## Controller
At a very high level, the main responsability of the Controller is work as the view layer. It exposes the API endpoints to the world.

There are the other responsabilites that the controller classes have:

* Intercepts incoming 
* Converts the payload of the request to the internal structure of the data
* Sends the data to Model for further processing
* Gets processed data from the Model and advances that data to the View for rendering

## Manager
These clasess know the business rules for each Service. Make business validations and process the requested data.

This class works with a Strategy pattern to define the action for each endpoint.
## Service
Are used internally to provide some boiler plate work that has no business domain meaning.
## Repository
This is the access data layer.
## Database
This is where the services data is stored.

# Users Service

# Reservations Service