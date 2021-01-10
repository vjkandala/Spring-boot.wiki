
Spring Boot Actuators : 

enable production-ready features to a Spring Boot application – without having to actually implement these things yourself.

http://www.baeldung.com/spring-boot-actuators

https://www.youtube.com/watch?v=FkA1k0WgAFw&list=PLq3uEqRnr_2HAlJ4C8rvU3jcO6gTyqNzZ&ab_channel=GreenLearner

* Monitor and Interact with our application
* context path (https://localhost:8080/actuator) - by default - health and info is displayed
* * management.endpoint.health.show-details=always(displays complete health)
* * info.app.encoding=UTF-8 (Display Info)
* * info.app.java.source=1.8
* * info.app.java.target=1.8
* * info.app.of.app=user management
* * management.endpoints.web.path=/user -- change url (localhost:8080/user) earlier it was localhost:8080/actuator
* * management.endpoints.enable-by-default = false - disable all end points
* * management.endpoints.web.exposure.include=* (Displays all endpoitns)
* Writing custom end point(https://www.youtube.com/watch?v=-HucZaTR9EA&list=PLq3uEqRnr_2HAlJ4C8rvU3jcO6gTyqNzZ&index=2&ab_channel=GreenLearner)
* * @EndPoint and Rest Template


