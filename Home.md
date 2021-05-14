# Geochron@home architecture

## Django

Geochron@home built on the Django web server framework. Django includes some functionality that is very useful for Geochron@home:

* An ORM, to allow Python code to treat Database rows as though they were normal Python objects (we are using Postgres for the database)
* Web views and forms, allowing the database objects to be created and updated via HTML web forms
* A template language, allowing the HTML forms (or JavaScript front-end code) to be generated based on Python code and data from the database
* Many security features-- normal session and user management with permissions, CSRF protection, email confirmation, password reset and more
* Django will generate database migration code automatically from changes to the Python "model" classes that represent database tables
* A standard admin interface, although we're not using it for much at the moment.

## Django REST Framework

The API is built with the Django REST Framework. A REST API is one that uses normal HTTP methods to do normal HTTP things. The
Django REST framework makes it easy to take database objects, parts of objects or networks of objects and render them as JSON.
HTTP methods include GET, DELETE, PATCH (update) and POST (create or anything else). We can therefore build an API to manage Projects, Samples, Grains and FissionTrackNumbering results without too much difficulty.

Using Django REST Framework rather than using Django is preferable because we do not have to hand-roll most of the permissions management, deal with converting to and from JSON and we get some standard ways of mapping database operations to HTTP methods for free.

Using Django at all rather than building a separate server is preferable so that we can use the same database objects for both, and the same user management (so the same logins work for both the website and the API).

## SimpleJWT

We use Django REST Framework's SimpleJWT integration for the API authentication. This means that we can avoid using the web sign-on method for the API, which would add complexity, add brittleness (because we would have to follow changes to the login pages) and prevent us from ascertaining our logged-inness simply (not that we do that yet). JWT is a standard way to authenticate a script to a web server.

# Fission Track Counting functionality

Fission Track Counting is implemented as a JavaScript front-end written on top of (amongst other libraries) jQuery and Leaflet (a framework for displaying maps as layers of bitmaps with markers and lines on top; we awkwardly map latitude and longitude onto y and x pixel co-ordinates of the crystal images). It uses jQuery `ajax` calls to interact with the Django server's endpoints to fetch images and pass back the positions of the identified fission tracks.

# Uploading crystal images

The original way this worked was that the images lived in files on a server. A script would copy files into a particular location and use credentials stored in environment variables to create appropriate `Project` and `Sample` objects (which Django would then save into the database) as the fictional administrator `john`. The database would store no information about grains that had been uploaded (beyond how many it thought there were).

This is limiting because it requires that uploaders have access to a shell on the server, so it limits it to highly trusted parties. It also prevents the front end from being scaled up across multiple machines should we need to, makes backing up the database difficult and complicates the code. However, it does save us from having to think about if and how Nginx should cache the images as it naturally serves them directly from the hard drive without the database's involvement.

Now we have `Grain`, `Region` and `Vertex` tables in the database to hold the grain information which will make uploading and downloading via any future API simpler.

The script still works, but are modified to use the new database structure.