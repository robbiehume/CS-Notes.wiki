Links
* [The 7 Most Important Software Design Patterns](https://learningdaily.dev/the-7-most-important-software-design-patterns-d60e546afb0e)

---

## MVC (Model-View-Controller)
* [MVC Codecademy notes](https://www.codecademy.com/article/mvc)
* **Model**: data representation of the components of the app, usually stored in a database
* **View**:
* **Controller**:

## Monolith vs Microservices
* [YouTube video](https://www.youtube.com/watch?v=CdBtNQZH8a4)
* **Monolith**
    * Server-side system based on single application
    * Easy to develop, deploy, and manage
    * Challenges:
        * Each part is highly dependent on other parts, something tends to break over time
        * Each part must be written in the same language / framework
        * Adding features becomes harder over time 
        * Hard to scale certain parts 
* **Microservices**
    * Each app function is its own independent containerized component and they interact with each other through APIs
    * Advantages    
        * Allows you to use different languages / frameworks for different components 
        * Because they are independent components, they can be deployed at different times
        * If one microservice goes down, the rest of the app is still functional 
        * Can scale each component individually 

## Singleton Pattern
* [Singleton Design Pattern Overview (Digital Ocean)](https://www.digitalocean.com/community/tutorials/java-singleton-design-pattern-best-practices-examples)

## Loose-coupling vs Tight-coupling
* Loose-coupling is where one object is not totally dependent on another object and it could be replaced easily in the future 
    * It is the preferred way 
    * Ex: you have a Computer class and need a hard drive
        * Instead of using a specified class, use a higher-level HardDrive parent class. This makes it easier if we want to swap the hard drive in the future 
      ```java
         // this is better                                         // this is worse
         class Computer {                                          class Computer {
             HardDrive hd = new SamsungHardDrive();                    SamsungHardDrive shd = new SamsungHardDrive();
         }                                                         }
      ```