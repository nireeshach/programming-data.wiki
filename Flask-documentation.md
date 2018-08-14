# FLASK
---------------------------------------------------------------------------
Flask is a micro web framework written in Python. It is classified as a microframework because it does not require particular tools or libraries.[3] It has no database abstraction layer, form validation, or any other components where pre-existing third-party libraries provide common functions. However, Flask supports extensions that can add application features as if they were implemented in Flask itself. Extensions exist for object-relational mappers, form validation, upload handling, various open authentication technologies and several common framework related tools. Extensions are updated far more regularly than the core Flask program.[4]Flask is commonly used with MongoDB which allows it more control over databases and history.



### Python Version:
       recommend using the latest version of Python 3. Flask supports Python 3.4

### Requirements:
Flask installation: pip install Flask
wtform install: pip instal wtforms
Pip install Flask_migrate
Pip install flask_sqlalchemy


### Basic example:
  from flask import Flask
  app = Flask(__name__)
  app.config["SECRET_KEY"] = "MYKEY"
  @app.route('/')
  def hello_world():
  return 'Hello, World!'


app = Flask(__name__, instance_relative_config=True) creates the Flask instance.
__name__ is the name of the current Python module. The app needs to know where it’s located to set up some paths, and __name__ is a convenient way to tell it that.


app.config.from_mapping() sets some default configuration that the app will use:
SECRET_KEY is used by Flask and extensions to keep data safe. It’s set to 'dev' to provide a convenient value during development, but it should be overridden with a random value when deploying.
@app.route() creates a simple route so you can see the application working before getting into the rest of the tutorial. It creates a connection between the URL /hello and a function that returns a response, the string 'Hello, World!' in this case.
Routing
     Modern web applications use meaningful URLs to help users. Users are more likely to like a page and come back if the page uses a meaningful URL they can remember and use to directly           visit a page.

    Use the route() decorator to bind a function to a URL.

### URL Building
    To build a URL to a specific function, use the url_for() function. It accepts the name of the function as its first argument and any number of keyword arguments, each corresponding to a                  variable part of the URL rule. Unknown variable parts are appended to the URL as query parameters.

### HTTP Methods
     Web applications use different HTTP methods when accessing URLs. You should familiarize yourself with the HTTP methods as you work with Flask. By default, a route only answers to GET         requests. You can use the methods argument of the route() decorator to handle different HTTP methods.

### Rendering Templates
     Generating HTML from within Python is not fun, and actually pretty cumbersome because you have to do the HTML escaping on your own to keep the application secure. Because of that               Flask configures the Jinja2 template engine for you automatically.

### Blueprints
A blueprint defines a collection of views, templates, static files and other elements that can be applied to an application. For example, let’s imagine that we have a blueprint for an admin panel. This blueprint would define the views for routes like /admin/login and /admin/dashboard. It may also include the templates and static files that will be served on those routes. We can then use this blueprint to add an admin panel to our app, be it a social network for astronauts or a CRM for rocket salesmen.

### Functional structure
       With a functional structure, you organize the pieces of your app by what they do. Templates are grouped together in one directory, static files in another and views in a third.




### Redirects and Errors
      To redirect a user to another endpoint, use the redirect() function; to abort a request early with an error code, use theabort() function



### Run The Application


     We can  Run the flask application using the flask command. Development mode shows an interactive debugger whenever a page raises an exception, and restarts the server whenever you make changes to the code.



    export FLASK_APP=flaskr
    export FLASK_ENV=development
    flask run

### Templates:
      When we run the server using flask, the views are calling render_template(), The template files will be stored in the templates directory inside the flaskr package.

Templates are files that contain static data as well as placeholders for dynamic data. A template is rendered with specific data to produce a final document. Flask uses the Jinja template library to render templates.

Jinja
               Jinja2 is a full featured template engine for Python. It has full unicode support, an optional integrated sandboxed execution environment, widely used and BSD licensed

      Example:



    {% extends "layout.html" %}
    {% block body %}
    <ul>
    {% for user in users %}
        <li><a href="{{ user.url }}">{{ user.username }}</a></li>
    {% endfor %}
    </ul>
  {% endblock %}

        Jinja2 is one of the most used template engines for Python. It is inspired by Django's templating system but extends it with an expressive language that gives template authors a more powerful set of tools. On top of that it adds sandboxed execution and optional automatic escaping for applications where security is important.

### WTForms:
Using Flask-WTF, we can define the form fields in our Python script and render them using an HTML template. It is also possible to apply validation to the WTF field.



We need to configure a secret key for security

### Form Classes:
       When using Flask-WTF, each web form is represented by a class that inherits from class Form. The class defines the list of fields in the form, each represented by an object. Each field object can have one or more validators attached; validators are functions that check whether the input submitted by the user is valid. Using the Flaskform class, we can create our own forms

WTforms package contains definitions of various form fields. Some Standard form fieldsare listed below.



Sr.No

Standard Form Fields & Description

1

TextField

Represents <input type = 'text'> HTML form element

2

BooleanField

Represents <input type = 'checkbox'> HTML form element





### WTForms validators:
The validate() function of form object validates the form data and throws the validation errors if validation fails. The Error messages are sent to the template. In the HTML template, error messages are rendered dynamically.

WTForms package also contains validator class. It is useful in applying validation to form fields. Following list shows commonly used validators.



Sr.No

Validators Class & Description

1

DataRequired

Checks whether input field is empty

2

Email

Checks whether text in the field follows email ID conventions

HTML Rendering of Forms
Form fields are callables that, when invoked, from a template render themselves to HTML. Assuming that the view function passes a NameForm instance to the template as an argument named form, the template can generate a simple HTML form as follows:

<form method="POST">
   {{ form.name.label }} {{ form.name() }}
   {{ form.submit() }}
</form>

Form Handling in View Functions
          The methods argument added to the app.route decorator tells Flask to register the view function as a handler for GET and POST requests in the URL map. When methodsis not given, the view function is registered to handle GET requests only.

Redirects and User Sessions
       A redirect is a special type of response that has a URL instead of a string with HTML code. When the browser receives this response, it issues a GETrequest for the redirect URL, and that is the page that is displayed. The page may take a few more milliseconds to load because of the second request that has to be sent to the server, but other than that, the user will not see any difference. Now the last request is a GET, so the refresh command works as expected. This trick is known as the Post/Redirect/Get pattern.

     In addition to the request object there is also a second object called session which allows you to store information specific to a user from one request to the next. This is implemented on top of cookies for you and signs the cookies cryptographically. What this means is that the user could look at the contents of your cookie but not modify it, unless they know the secret key used for signing.

Message Flashing
      Sometimes it is useful to give the user a status update after a request is completed. This could be a confirmation message, a warning, or an error. A typical example is when you submit a login form to a website with a mistake and the server responds by rendering the login form again with a message above it that informs you that your username or password is invalid.





Reference:

https://www.safaribooksonline.com/library/view/flask-web-development/9781491947586/ch04.html

http://flask.pocoo.org/