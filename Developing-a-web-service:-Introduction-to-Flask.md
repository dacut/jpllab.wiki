# About Flask
[Flask](http://flask.pocoo.org/) makes it easy to develop RESTful microservices, including HTML-based websites. It includes a templating engine, [Jinja2](http://jinja.pocoo.org/docs/2.9/).

Here's the canonical Hello World example for Flask:

    from flask import Flask
    app = Flask(__name__)
    
    @app.route("/")
    def hello():
        return "Hello World!"

Jinja templates are great for reusing bits of functionality and including basic sequential programming constructs: for loops, conditionals, functions (blocks in Jinja parlance).

    <title>{% block title %}{% endblock %}</title>
    <ul>
    {% for user in users %}
      <li><a href="{{ user.url }}">{{ user.username }}</a></li>
    {% endfor %}
    </ul>

