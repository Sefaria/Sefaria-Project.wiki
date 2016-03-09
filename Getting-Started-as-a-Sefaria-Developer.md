There are two primary ways to interact with Sefaria.  

One way is through the API, requests data with GET requests, and changing data with POST requests. The API is reasonably well (but not completely) documented in the [[API Documentation]].  In the codebase, URL mapping for API methods are defined at the top of [/sefaria/urls.py](https://github.com/Sefaria/Sefaria-Project/blob/master/sefaria/urls.py) and are generally implemented in [/reader/views.py](https://github.com/Sefaria/Sefaria-Project/blob/master/reader/views.py) and have names that end in `_api`. 

The other way to interact with Sefaria is through Python code. Using python code is always faster than using the API, but can only be done with shell access to the server that you're working on.  Python scripts generally load the Sefaria code base with `from sefaria.model import *`.  That loads the most commonly used classes and methods.  See [the sefaria.model __init__.py](https://github.com/Sefaria/Sefaria-Project/blob/master/sefaria/model/__init__.py) for exactly what symbols become available with that import. 

For convenience, there is a [[Command Line Interface]] script, which sets the appropriate environment variables and imports `sefaria.model`.  The command line interface can be executed from the `Sefaria-Project` directory with `cli -i`

[Code Documentation on Read the Docs](http://sefaria-project.readthedocs.org/en/latest/)
[[Index Records for Simple & Complex Texts]]