
## General
* [Good tutorial (Real Python)](https://realpython.com/get-started-with-django-1/)
* [Django docs tutorial](https://docs.djangoproject.com/en/5.1/intro/overview/)
* [W3 schools tutorial](https://www.w3schools.com/django/index.php)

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
* `python manage.py runserver <optional_port_num>`: starts the project server


## Components:
* **Apps:** At the heart of every Django website is apps, which are small pieces of the project that make up the entire website
  * Apps typically contain some kind of database models, URLs, views, and other info about about a particular part of the website
* **Views:** functions that are in charge of processing a users request when they visit a certain URL or endpoint on the website.
* **URL Routing:** to handle URL routing in a Django app, you create URL patterns in a list and attach different paths to those views
  * This is how Django knows which view to fire off when a user visits a URL on the website

## Files
### `urls.py`: URL paths mapped to different views
* This can be at the project or app level
* project-level (`my_project/my_project/urls.py`)
  ```py
  from django.contrib import admin
  from django.urls import path, include
  
  urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('my_app.urls')) # this will forward all URLs that start with / to the my_app urls.py and be routed from there
  ]
  ```
* app-level (`my_project/my_app/urls.py`)
  ```py
  from django.urls import path
  from . import views  # gets all the local views
  
  urlpatterns = [
    path('', views.hello_world, name='hello'),  # this will map / to the views.hello_world() function
    path('todos/', views.todos, name='Todos')
  ]
  ```
### Paths
* Path variables
  * `path('<int:id>, views.index, name='index')`: looks for an integer in the path and passes it to `index()`
  * Other types:
    * `<str:name>` (name is just the variable name)

### `views.py`: handle different URL paths
* ```py
  from django.shortcuts import render, HttpResponse
  from .models import TodoItem

  def hello_world(request):
    return HttpResponse('hello world')
    # or you can render a template, e.g. return render(request, 'home.html')

  def todos(request):
    items = TodoItem.objects.all()
    return render(request, 'todos.html', {'todos': items})
  ```
* Different modules:
  * HttpResponse

### `templates/`: holds different HTML templates (can be at the project or app level)
* For app templates, they need to be under app_name/templates/app_name
* Can use blocks to extend templates and fill in variables
  * `home.html` (extends a `base.html` template that already exists: [link](https://pastebin.com/AMzZVL12))
    ```py
    {% extends 'base.html' %} 
    {% block title %} Home Page {% endblock%}
    {% block content %}
      <p>this is the home page</p>
    {% endblock %}
    ```

### `models.py`: holds the database models
* Need to register models in `admin.py`
* Any time you make a change to your database models, you need to make a "migration"
  * `python manage.py makemigrations`
  * `python manage.py migrate`
  * The migration is some automated code that Django will apply to the database, which allows you to change your models and update them, while maintaining that data and not breaking any previous schema or data
* ```py
  from django.db import models

  class TodoItem(models.Model):
    title = models.CharField(max_length=200)
    completed = models.BooleanField(default=False)
  ```

### `admin.py`: registers your database models from `models.py`
* ```py
  from django.contrib import admin
  from .models import TodoItem

  admin.site.register(TodoItem)
  ```

### `forms.py`: define forms for HTML templates
* ```py
  from django import forms

  class CreateNewList(forms.Form):
    name = forms.CharField(label='Name', max_length=200)
    check = forms.BooleanField()
  ```

## Class Model Objects
**`TodoList` is just an example**

### Creating an object
* `t = TodoList(name='List 1')`
* `t.save()`

### Object methods
* Get all objects: `TodoList.objects.all()`
* Get objects by attribute: `TodoList.objects.get(<attr>=<attr_val>)`
  * Get by id: `TodoList.objects.get(id=1)`
  * Get by name (if it has that attribute): `TodoList.objects.get(name='List 1')`
* Filter: `TodoList.objects.filter(<attr_functions>)`
  * `TodoList.objects.filter(name__startswith="Robbie")`
* Delete: `TodoList.objects.get(id=1).delete()`

### Foreign Key Objects
* If a class has a foreign key of another object, then you can create that class through the foreign key class
* Ex:
  * ```py
    class Item(models.Model):
       todolist = models.ForeignKey(TodoList, on_delete=models.CASCADE)
       text = models.CharField(max_length=300)
    ```
  * Create `Item` for `TodoList` `t`: `t.item_set.create(text='groceries')`
  * Query `Item`s: t.item_set.all()
    * NOTE: `item_set` is because the class name is Item; it follows the structure of `<lowercase_class_name>_set`

## Admin Panel
### Create a user
* `python manage.py createsuperuser`

## Forms

## [Templates Wiki Page](https://github.com/robbiehume/CS-Notes/wiki/Python-Templates)
* Click above link to see Python templating and differences between Django Template Language (DTL) and Jinja2