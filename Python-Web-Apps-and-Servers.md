## General
* [Using a web server in front of application server](https://medium.com/analytics-vidhya/why-use-nginx-for-flask-django-ror-d31a00de2141)
* [Nginx with uWSGI, Flask, and linux service](https://medium.com/swlh/deploy-flask-applications-with-uwsgi-and-nginx-on-ubuntu-18-04-2a47f378c3d2)

# WSGI (Web Server Gateway Interface)
* [WSGI overview (with helpful diagrams)](https://www.fullstackpython.com/wsgi-servers.html)
* WSGI is the standard interface that modules and containers could implement and is the accepted approach for running Python web applications 
* **Why use WSGI and not just point a web server directly at an application?**
    * _WSGI gives you flexibility_: developers can swap out web stack components for others. For example, you can switch from Gunicorn to uWSGI without modifying the application or framework that implements WSGI
    * _WSGI servers promote scaling_: serving thousands of requests for dynamic content at once is the domain of WSGI servers, not frameworks
      * WSGI servers handle processing requests from the web server and deciding how to communicate those requests to an application framework's process
      * The segregation of responsibilities is important for efficiently scaling web traffic
* <img src="https://github.com/robbiehume/CS-Notes/assets/64663489/e50536cf-eaa1-44b6-9589-89340961c79d" width="300">


# [Django](./Django)
### General
* [Good tutorial](https://realpython.com/get-started-with-django-1/)
* [Django docs tutorial](https://docs.djangoproject.com/en/5.1/intro/overview/)

### Overview
* Uses a design similar to MVC, called MVT (model, view, template)
  * The **view** and **template** in Django’s MVT pattern make up the **view** in the MVC pattern of other web frameworks
  * Although it’s based on the MVC pattern, Django handles the **controller** part itself
    * There’s no need to define how the database and views interact, it’s all done for you
* Benefits of Django: rapid development, provides extensive library (security, sessions, authentication, etc.), it's very scalable 

# [Flask](./Flask)