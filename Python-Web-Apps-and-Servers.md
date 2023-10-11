## General
* [Using a web server in front of application server](https://medium.com/analytics-vidhya/why-use-nginx-for-flask-django-ror-d31a00de2141)

# WSGI (Web Server Gateway Interface)

# Django
* Uses a design similar to MVC, called MVT (model, view, template)
* Benefits of Django: rapid development, provides extensive library (security, sessions, authentication, etc.), it's very scalable 

Components:
* **Apps:** At the heart of every Django website is apps, which are small pieces of the project that make up the entire website
    * Apps typically contain some kind of database models, URLs, views, and other info about about a particular part of the website
* **Views:** functions that are in charge of processing a users request when they visit a certain URL or endpoint on the website.
* **URL Routing:** to handle URL routing in a Django app, you create URL patterns in a list and attach different paths to those views
    * This is how Django knows which view to fire off when a user visits a URL on the website

# Flask
* d