# Django

##MVC

Django's MVC based design is beautiful:
1.ORM (object relational mapping): define your data model in the form of Python class. ORM connects the model and relational database, and you will get a very easy to use database API. At the same time, you can also use the original SQL sentences in Django.
2.URL dispatch: using regular expressions to match URLs, you can design arbitrary URLs without framework specific restrictions. As flexible as you like.
3.Template system: using Django's powerful and extensible template language, you can separate design, content and Python code. And it is inheritable.
4.Form processing: you can easily generate a variety of form models to achieve the validity of forms. You can easily generate the corresponding form from the model instance you defined.
5.Cache system: can be hung in memory buffer or other framework to achieve super buffer - to achieve the granularity you need.
6.Session, user login and permission check, rapid development of user session function.
7.Internationalization: built in internationalization system, convenient to develop websites in multiple languages.
8.Automated management interface: you don't need to spend a lot of work creating people to manage and update content. Django comes with an admin site, similar to the content management system.

## Working mechanism
1. When starting Django server with manage. Py runserver, settings. Py in the same directory will be loaded. This file contains configuration information in the project, such as urlconf, etc. the most important configuration is root_ Urlconf, which tells Django which Python module should be used as the urlconf of the site. The default is URLs. PY

2. When accessing the URL, Django will follow the root_ The setting of urlconf to load urlconf.

3. Then match the urlpatterns in urlconf one by one. If found, the associated view function is called with the httprequest object as the first parameter (usually request)

4. Finally, the view function returns an httpresponse object

## Version
Django 1.0 has established a powerful and complete document system, covering all aspects of Django, and is suitable for readers and developers at all levels. It also includes several simple examples, with which you can follow them step by step to experience the beauty of Django.

Django version mainly consists of the following parts:

First steps, which provides a quick start tutorial, can start using Django soon

The model layer, which introduces Django's abstract model layer

The view layer introduces Django's view layer

The template layer, which introduces Django's template layer

Forms, a series of tools provided by Django to help use forms

The development process introduces a series of tools provided by Django for development and testing

The admin introduces the tools provided by Django for site and content management

Security, a tool provided by Django for site security control

Internationalization and localization, introducing the tools provided by Django for globalization and localization

Performance and optimization, introducing the tools and suggestions provided by Django for performance and optimization

Python compatibility, which introduces Django's compatibility in different Python environments (Jython and python 3)

Geographic Framework, introducing the location related tools provided by Django

Common web application tools, introduce some common web application tools provided by Django (such as RSS, etc.)

Other core functionalities, introduce other important tools provided by Django (such as jump, routing, etc.)

The Django open source project introduces some contents of Django as an open source project, such as design philosophy, how to participate in development, etc.

