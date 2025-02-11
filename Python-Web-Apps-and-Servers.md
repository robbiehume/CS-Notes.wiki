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


# Django
## General
* [Good tutorial](https://realpython.com/get-started-with-django-1/)
* [Django docs tutorial](https://docs.djangoproject.com/en/5.1/intro/overview/)

## Overview
* Uses a design similar to MVC, called MVT (model, view, template)
  * The **view** and **template** in Django’s MVT pattern make up the **view** in the MVC pattern of other web frameworks
  * Although it’s based on the MVC pattern, Django handles the **controller** part itself
    * There’s no need to define how the database and views interact, it’s all done for you
* Benefits of Django: rapid development, provides extensive library (security, sessions, authentication, etc.), it's very scalable 


## Project structure
* A Django website consists of a single **project** that's split into separate **apps**
  * The idea is that each app handles a self-contained task that the site needs to preform
* A Django project contains at least one app. But even when there are more apps in the Django project, you commonly refer to a Django project as a **web app**
* A Django site starts off as a project, and you build it up with a number of applications that each handle separate functionality. Each app follows the model-view-template pattern
* **Project**:
  * The Django project holds some configurations that apply to the project as a whole, such as project settings, URLs, shared templates and static files
* **App**:
  * Each app can have its own database, and it’ll have its own functions to control how it displays data to the user in HTML templates
  * Each app also has its own URLs as well as its own HTML templates, and static files, such as JavaScript and CSS

### Files / commands
* `django-admin start-project <project_name>`: creates a new project
* `__init__.py`: tells Python to treat the directory
* `asgi.py`/`wsgi.py`: they allow django to communicate with the web server; you don't have to deal with them yourself
* `settings.py`: overall settings file
* `urls.py`: used to configure URL routes
  * This can be at the project- or app-level
* `manage.py`: a special command line tool to do different things
* `python manage.py startapp <app_name>` (run from within project): create a new app
  * Then go into the project subdirectory (<proj_name>/<proj_name>) and add the app_name to `settings.py` `INSTALLED_APPS` list


## Components:
* **Apps:** At the heart of every Django website is apps, which are small pieces of the project that make up the entire website
    * Apps typically contain some kind of database models, URLs, views, and other info about about a particular part of the website
* **Views:** functions that are in charge of processing a users request when they visit a certain URL or endpoint on the website.
* **URL Routing:** to handle URL routing in a Django app, you create URL patterns in a list and attach different paths to those views
    * This is how Django knows which view to fire off when a user visits a URL on the website

# Flask
* d