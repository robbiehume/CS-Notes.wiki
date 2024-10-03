Links
* [The 7 Most Important Software Design Patterns](https://learningdaily.dev/the-7-most-important-software-design-patterns-d60e546afb0e)

---
## Comparison (low to high level)
* **Design Patterns**: reusable, lower-level solutions to common coding problems (focused on object/class design)
* **Design Principles**: higher-level guidelines to help developers write clean, maintainable code (focused on code quality and maintainability)
* **Software Architecture**: the highest-level, structural design of an entire system, focusing on its components, their relationships, and how they meet system-wide requirements (focused on system organization)

# <h1 align="center">Design Patterns</h1>
* [The 7 Most Important Software Design Patterns](https://learningdaily.dev/the-7-most-important-software-design-patterns-d60e546afb0e)
* **Definition**: design patterns are reusable solutions to common problems that software developers face. They are best practices that help structure code in a way that addresses specific issues, such as object creation or object interaction
* **Focus**: patterns offer solutions at the **class** and **object** level and are more concrete than design principles
* **Use Case**: design patterns are often implemented within a system’s design to solve particular coding problems, such as how objects should interact, be created, or behave
* Design patterns in programming paradigms: 
  * **OOP**: most design patterns are more common in **OOP** because they are based on concepts like **inheritance**, **encapsulation**, and **polymorphism**
  * **Functional programming** (FP): some patterns (like **Strategy** or **Builder**) can be adapted for use in FP, where functions are treated as first-class citizens
    * However, patterns like **Singleton** and **Factory** are less relevant because FP tends to avoid mutable state and emphasizes function composition over object management
  * **Procedural programming**: while patterns like **Command** and **Template Method** can be applied, procedural programming doesn't inherently encourage the same abstraction levels as OOP, so fewer patterns are needed

## Singleton Pattern
* [Singleton Design Pattern Overview (Digital Ocean)](https://www.digitalocean.com/community/tutorials/java-singleton-design-pattern-best-practices-examples)

## Factory Method

## Strategy

## Observer

## Builder

## Adapter

## State

# <h1 align="center">Design Principles</h1>
* **Definition**: design principles are fundamental guidelines that lead to better code structure and system maintainability. These are high-level rules that help prevent common problems in software development, such as tightly coupled code or hard-to-modify systems
* **Focus**: they address the **quality** of software and help developers write more maintainable, scalable, and flexible code
* **Use Case**: design principles guide developers in making informed choices when writing or refactoring code, ensuring it is clean, maintainable, and follows best practices

## Cohesion vs Coupling
### Loose-coupling vs Tight-coupling
* Loose-coupling is where one object is not totally dependent on another object and it could be replaced easily in the future 
    * It is the preferred way 

## SOLID Design Principle ([link](https://www.digitalocean.com/community/conceptual-articles/s-o-l-i-d-the-first-five-principles-of-object-oriented-design))
* **`S`ingle-responsibility principle**:
    * There should never be more than one reason for a class to change. In other words, every class should have only one responsibility / job
* **`O`pen-closed principle**:
    * Objects or entities should be open for extension, but closed for modification
* **`L`iskov substitution principle**:
    * Every subclass or derived class should be substitutable for their base or parent class
* **`I`nterface segregation principle**:
    * A client should never be forced to implement an interface that it doesn't use, or clients shouldn't be forced to depend on methods that they don't use
* **`D`ependency inversion principle**:
    * Entities must depend on abstractions, not on concretions. It states that the high-level module must not depend on the low-level module, they should depend on abstractions


# <h1 align="center">Software Architecture</h1>
* **Definition**: architecture is the high-level structure of an entire system. It defines how software components (subsystems, services, etc.) interact, how they are organized, and how they meet both functional and non-functional requirements
* **Focus**: architecture handles the overall system design and its interaction with external systems, ensuring scalability, performance, security, and fault tolerance
* **Use Case**: software architecture defines how the components of a system are organized and interact, ensuring the system meets its goals, such as being scalable, resilient, or performant. It's critical when designing large, distributed systems like web applications or enterprise-level software

## MVC (Model-View-Controller)
* [MVC Codecademy notes](https://www.codecademy.com/article/mvc)
### Model (Data): 
* Represents the **data and business logic** of the application
* Handles data manipulation, interactions with the database, and any calculations or rules that define how data is processed
* Acts as the **central source of truth** for the application's data
* **Example**: In a blog application, the `Post` model would handle the structure and behavior of a blog post (e.g., title, content, author) and how it’s stored or retrieved from the database

### View (UI):
* Handles the **presentation layer** and defines how data is displayed to the user
* Displays information from the model but does not directly modify it
* Can be represented by templates, HTML, or any visual elements that the user interacts with 
* **Example**: The view would render a list of blog posts on a page, showing the title and content in a user-friendly format

### Controller (Logic):
* Handles input from the user and updates the Model and/or View accordingly 
* Acts as an **intermediary between the Model and View**
* Receives user input, processes it (often by interacting with the Model), and then updates the View accordingly
* Defines the application's flow, routing requests to the appropriate model and view
* **Example**: The controller takes a request to view a specific blog post, retrieves the relevant data from the Post model, and then passes it to the view to display

### Key benefits
* **Separation of concerns**: Each component has a specific role, which makes the application easier to manage and maintain.
* **Scalability and flexibility**: MVC is widely used because it allows for modular design, making it easier to scale and modify individual components without affecting the entire application

## Layered architecture 
* Separates concerns into different layers, typically:
  * Presentation Layer: handles user interaction (similar to View)
  * Business Logic Layer: processes data (similar to Model)
  * Data Access Layer: manages database interaction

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
