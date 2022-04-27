Links
* [What is a REST API?](https://www.youtube.com/watch?v=lsMQRaeKNDk)
* [Web Server Concepts and Example](https://www.youtube.com/watch?v=9J1nJOivdyw)

***

## **HTTP**
* HTTP is stateless, every request is completely independent 
* Can think of HTTP as the "language" that the web server and web client use to communicate
* HTTP is just based on human-readable text 
* HTTP is an application layer protocol
* HTTP responses aren't just web pages, in can also include:
    * JavaScript, JSON, images, video chunks, etc. 

**HTTP Methods:**
* **GET**: retrieve data from a specified resource
* **POST**: submit data to be processed to a specific resource 
* **PUT**: update a specified resource 
* **DELETE**: delete a specified resource 

**HTTP Status Codes**
* 1xx - Informational: request received / processing
* 2xx - Success: successfully received, understood, and accepted
    * `200` - OK
    * `201` - OK created
* 3xx - Redirect: further action must be taken / redirect 
    * `301` - Moved to new URL
    * `304` - Not modified (Cached version) 
* 4xx - Client Error: request does not have what it needs 
    * `400` - Bad request
    * `401` - Unauthorized 
    * `404` - Not found
* 5xx - Server Error: server failed to fulfill an apparent valid request
    * `500` - Internal server error


## **REST API**
**API** (Application programming interface): contract provided by one piece of software to another 
* Structured request and response
* Is a way for two separate pieces of software to communicate with each other 
    
**REST** (**Re**presentational **S**tate ******T******ransfer): architecture style for designing networked applications
* Relies on **stateless, client-server protocol**, usually **HTTP**
* Treats objects on server-side as resources that can be created or destroyed
    * Ex. of server-side object: a blog post in a database  
* Usually returns JSON data

**REST API Benefits**
* Simple / standardized
* Scalable / stateless
* High performance, mostly due to caching

**Authentication:**
* Some APIs require authentication to use their service
* Can be done with OAUTH token

## **Web Servers**
* A web server is essentially just a piece of software that serves web content
    * While it helps to have dedicated hardware for it, it can run on any computer 
* To serve web content, a web server listens on a port for a request sent via a transport protocol and returns a response with the requested resource 

**Web Server Static vs Dynamic Routing**
* **Static Routing**: web server serves actual file out of a folder 
* **Dynamic Routing**: serve the content dynamically from a database depending on the user or other different data 
    * Does this by sending all requests to a single file that serves as an entry point for the web app which will dynamically return a response based on certain parameters



