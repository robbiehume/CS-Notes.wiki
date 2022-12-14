General notes
* Spring is an open-source Java framework that can be used to build RESTful web applications 
* It can be used for the MVC design pattern 
* Similar to Node.js, Django, etc., but for Java
* Spring contains templates for many different kinds of applications (Spring Cloud, Spring Web, Spring Services, Spring Boot, etc.)
* Spring Boot is an extension of the Spring framework, which eliminates the boilerplate configurations required for setting up a Spring app and allows for quick development 

**Annotations**:
* Annotations (used by the `@` symbol), are built-in units of Spring code that make complex functionality readily available 
* For example, `@GetMapping("/helloworld")` annotation means that the annotated method will be executed every time the app receives a GET request to the `/helloworld` endpoint

## Java Web Apps 
* [Java servlets vs Spring MVC](https://stackoverflow.com/questions/10775522/raw-servlet-vs-spring-mvc)
* [Tomcat vs Apache http server](https://www.theserverside.com/video/Tomcat-vs-Apache-HTTP-Server-Whats-the-difference)
* Tomcat allows us to have dynamic content from Java programs 
<img src="https://cdn.ttgtmedia.com/rms/onlineimages/serverside-three_tier_arch-f.png" width="500">

## Setup and structure 
* [start.spring.io](https://start.spring.io) can be used to quickly build a new Spring Boot project 
* Spring Boot projects are organized by a predefined Maven folder structure
* Main files in every Spring Boot project:
    * `pom.xml`: specifies and loads important project data, such as configuration, build profiles, and dependencies
        * POM stands for Project Object Model
    * `application.properties`: a config file that specifies the properties of your Spring application 
        * Examples of application properties can include JSON properties, data properties, server properties, etc. 
        * A Spring application will read and load properties specified in `application.properties` during project build 
        * Located in `src/main/resources`
    * `<ProjectName>Application.java`: contains the main() method
        * Located in `src/main/java/com/<ProjectName>`





