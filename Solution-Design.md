# Solution Architecture
The solution design for this campsite involves a REST full API implemented with microservices.
Each microservice will be built using Java 8, Spring boot and an embebed H2 Database filepersisted.

![Solution Architecture](https://image.ibb.co/nK3NFA/Selection-080.png)

# Service Architecture
The high level architecture design will involves an MVC pattern.
The manager classes have an Strategy pattern implemented for each required action
![Service Architexture](https://image.ibb.co/miy3oV/Selection-078.png)