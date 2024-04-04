# Introduction
This project aims to provide a better communication between craftsmen in the community, it enables them to work on projects together, plan, collborate and share resources, they can join projects based on their skill and have tasks assigned to them by leaders all through API'S and a whole bunch of features that you are going to see!

# Requirements Analysis
We anaylzed the requirements and desgined our UML Class Diagram.

![](https://github.com/NabeelJamous/communicraft/blob/master/wiki_images/image.png)



# Architecture
The architecture style we used for this project is the [Layered Architecure](https://cs.uwaterloo.ca/~m2nagapp/courses/CS446/1195/Arch_Design_Activity/Layered.pdf), we analyzed the project requirements and concluded that it's the best fit for our project, because we needed a controller layer that interacts with the requests coming to the server and sending back a response, we needed a model layer to put our dto's and entities in, and the service layer that implements all the services and business logic. and the repository layer that communicates with the database layer. So in summary the flow of control is like this: the controller revieves the request, extracts the data from it and passes it to the service layer, the service layer handles the business logic and executes the required functionality by communicationg with the model layer, the model layer then communicates with the repository layer that gets the data from the database and then passes the response all the way back to the controller layer.

# Technologies 
We used [Java Spring Boot](https://spring.io/projects/spring-boot) to create this project, we used it because Java is our favourite language and because we wanted to use the [Object Oriented Programming Paradigm](https://www.spiceworks.com/tech/devops/articles/object-oriented-programming/) because we organized everything into packages and classes, we took it as a chance to learn a new skill which is Spring Boot, and throught this journey we found out how easy this framework is and how resoureful and impactful it is, it has a lot of **annotations** that you can use that replaces a lot of code. I will list some of its advantages from their website:

* Rapid Development: Spring Boot provides a range of tools and features that simplify the development process, allowing developers to quickly set up and configure applications without the need for extensive boilerplate code.

* Convention over Configuration: Spring Boot follows the principle of "convention over configuration," which means that it provides sensible defaults and configurations out-of-the-box. Developers can focus more on writing business logic rather than spending time on configuring the application.

* Auto-configuration: Spring Boot's auto-configuration feature automatically configures the application based on dependencies present in the classpath. This eliminates the need for manual configuration in many cases, reducing development time and effort.

* Embedded Servers: Spring Boot comes with embedded servers (such as Tomcat, Jetty, or Undertow) which allow developers to package the application as a standalone JAR file, making deployment and distribution simple and efficient.

* Microservices Support: Spring Boot is well-suited for building microservices architectures. It provides features like embedded servers, easy configuration, and support for various cloud platforms, facilitating the development and deployment of microservices-based applications.

* Spring Ecosystem Integration: Spring Boot seamlessly integrates with the wider Spring ecosystem, including Spring Framework, Spring Data, Spring Security, and other Spring projects. This allows developers to leverage the extensive features and functionalities offered by Spring for building robust and scalable applications.

* Actuator: Spring Boot Actuator provides built-in endpoints for monitoring and managing the application at runtime. Developers can easily monitor application health, gather metrics, and manage application configurations using Actuator endpoints.

* Community and Support: Spring Boot has a large and active community of developers, which means that developers can easily find documentation, tutorials, and community support for any issues they encounter during development.

We used [Inelliji](https://www.jetbrains.com/idea/?var=1) as our IDE, [MySQL phpMyAdmin](https://www.phpmyadmin.net/) database, [drawio](https://www.drawio.com/) for UML, and [Postman](https://www.postman.com/) for api testing and documentation.




