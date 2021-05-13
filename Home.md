# Geochron@home architecture

## Django

Geochron@home built on the Django web server framework. Django includes some functionality that is very useful for Geochron@home:

* An ORM, to allow Python code to treat Database rows as though they were normal Python objects
* Web views and forms, allowing the database objects to be created and updated via HTML web forms
* A template language, allowing the HTML forms (or JavaScript front-end code) to be generated based on Python code and data
* A standard admin interface, although we're not using it for much at the moment.

The API is build with the Django REST Framework. A REST API is one that uses normal HTTP methods to do normal HTTP things. The
Django REST framework makes it easy to take database objects, parts of objects or networks of objects and render them as JSON.
HTTP methods include GET, DELETE, PATCH (update) and POST (create or anything else). We can therefore build an API to manage Projects, Samples, Grains and FissionTrackNumbering results without too much difficulty.
