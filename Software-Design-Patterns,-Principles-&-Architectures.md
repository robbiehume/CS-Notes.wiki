Links
* [The 7 Most Important Software Design Patterns](https://learningdaily.dev/the-7-most-important-software-design-patterns-d60e546afb0e)

---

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
