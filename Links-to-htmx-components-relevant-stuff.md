# Components

* [django-template-partials](https://github.com/carltongibson/django-template-partials)
* [Slippers](https://mitchel.me/slippers/)
* [django-components](https://github.com/EmilStenstrom/django-components)
* [django-web-components](https://github.com/Xzya/django-web-components)
  * No javascript
  * Adds templatetags, adds to syntax
  * Template in separate file by default, can be incorporated directly via render-method
* [Tetra](https://www.tetraframework.com/)
  * Puts every component thing into a python class:
    * css
    * templates
    * static files
    
    While it is possible to also import from files this is not the documented, preferred way.
  * Deeply dependent on alpine.js
  * Rewrites DOM
  * Slow
 
# Examples, patterns, tips

* [django-htmx-patterns repo](https://github.com/spookylukey/django-htmx-patterns)
* [Tips for django-htmx](https://django-htmx.readthedocs.io/en/latest/tips.html)
* [Blogpost on full-page reload alternatives](https://betterprogramming.pub/how-to-handle-full-page-reloads-with-django-and-htmx-a9a7ef2e4b1c)