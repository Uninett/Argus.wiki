# Fragment handlers

Only handles templates

* [django-template-partials](https://github.com/carltongibson/django-template-partials)
  * No javascript
  * Does not add syntax
  * Good thing: Two tags, "partial" and "partialdef", does not pollute templatetag namespace further
  * Partials can be reused by include
  * A partial can be repeated
  * Defined inline and at the start
* [django-render-block](https://github.com/clokep/django-render-block)
  * No javascript
  * Does not add syntax
  * Need to update every view because using new function to render
  * A block can not be repeated
  * Defined inline
* [Slippers](https://mitchel.me/slippers/)
  * No javascript
  * Adds syntax
  * Adds dynamic templatetags
  * Bad thing: pollutes namespace, can clash with existing tags
  * Bad thing: configured via yaml
* [django-web-components](https://github.com/Xzya/django-web-components)
  * No javascript
  * Adds syntax
  * Adds dynamic templatetags
  * Adds syntax
  * Template in separate file by default, can be incorporated directly via render-method
  * Bad thing: pollutes namespace, can clash with existing tags

# Component frameworks

Bundles staticfiles with an actual component

* [django-components](https://github.com/EmilStenstrom/django-components)
  * No javascript
  * Does not live inside apps
  * Puts every component thing into the same folder
  * Bad thing: Needs its own staticfiles-finder in order to not treat templates as static files
  * Good thing: One tag "component", does not pollute templatetag namespace
  * Can have everything in a single file, in Python
  * Needs updates to STATICFILES_DIRS

  Possibly incompatible with theming since staticfiles/templates cannot be overridden
* [Tetra](https://www.tetraframework.com/)
  * Javascript
  * Puts every component thing into a python class. While it is possible to also import from files this is not the documented, preferred way.
  * Deeply dependent on alpine.js
  * Rewrites DOM
  * Slow
 
# Examples, patterns, tips

* [django-htmx-patterns repo](https://github.com/spookylukey/django-htmx-patterns)
* [Tips for django-htmx](https://django-htmx.readthedocs.io/en/latest/tips.html)
* [Blogpost on full-page reload alternatives](https://betterprogramming.pub/how-to-handle-full-page-reloads-with-django-and-htmx-a9a7ef2e4b1c)