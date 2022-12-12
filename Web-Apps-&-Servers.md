Links
* [Web Server Concepts and Example](https://www.youtube.com/watch?v=9J1nJOivdyw)
* [How the Web Works (Article)](https://academind.com/tutorials/how-the-web-works)
* https://github.com/robbiehume/CS-Notes/wiki/REST-API-&-HTTP


Misc.
* Linux netstat to see network connections, ports, and processes using them ([link])(https://www.howtogeek.com/513003/how-to-use-netstat-on-linux/)
***

## **Web Servers**
* A web server is essentially just a piece of software on a dedicated computer server that serves web content
    * While it helps to have dedicated hardware for it, it can run on any computer 
* To serve web content, a web server listens on a port for a request sent via a transport protocol and returns a response with the requested resource 
* A web server can "listen" on many different different ports, but most commonly 80 (HTTP) and 443 (HTTPS)
* A response can include resources such as HTML, JSON, JS, images, etc.


**Web Server Static vs Dynamic Routing**
* **Static Routing**: web server serves actual file out of a folder 
* **Dynamic Routing**: serve the content dynamically from a database depending on the user or other different data 
    * Does this by sending all requests to a single file that serves as an entry point for the web app which will dynamically return a response based on certain parameters


## Websites / Web Apps
* **Static website**: the resources it retrieves don't change
    * A static website is like ordering takeout, but modern web apps are like dining in person at a sit-down restaurant which comes with a lot more complexity 
* **Dynamic website**: resources and webpage can adapt depending on different factors (date, user, location, etc.)
    * This is done with back-end logic  

## Web app / web server flow
* Client (browser) will send an HTTP request to the web server, requesting a web page or some other resource 
* The server will return the necessary resource 
    * There may also be an application server that holds servlets that the web server can retrieve to handle a request by the client 



## Apache Web Server 
* [Install Apache Web Server on CentOS](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-centos-8)
* Most popular web server software (around 60% of web servers)
* Uses Apache httpd (apache2) to listen and respond to network requests
*


## API vs Web Services vs Microservices
* [Link](https://www.decipherzone.com/blog-detail/api-vs-web-services-vs-microservices)
* **Web services**:
    * Web services are a set of technologies and rules that enable two or more components on the web to interoperate and talk to each other 
    * All web services are APIs, but only some APIs are web services 
* **Microservices**:    
    * Microservices are architectural styles used in modern web apps that require more fragmented functionality 
    * Each service is a modular, unique process that can be deployed independently 


